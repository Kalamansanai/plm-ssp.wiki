## Main concepts

Calibration is done for multiple reasons:
 - the orientation / position of the camera might slightly change either accidentally, or when
   replacing the camera. If we can automatically transform the new image to show the tray in the
   (almost) exact same location on the image as previously, we don't have to manually readjust the
   templates
 - we can stretch out the tray to cover the entire image. This might make sense for a few reasons:
    - for the stream on the UI, this makes better use of UI space (we only care about the tray,
      not about the surrounding area)
    - templates will always be aligned to the X and Y axis, which is what the detection algorithm
      expects
    - in the future, parts of the image outside the tray won't interfere with object detection

Some details:
 - automatic calibration relies on QR codes
 - manual calibration does not need QR codes at all
 - we need to manually calibrate at least once (to determine the tray keypoints) for automatic
   calibration to work
 - auto recalibration gets more inaccurate as the camera deviates from its previous position, but
   for small movements, it's usable. This is due to treating the transformation as 2D when it's
   actually 3D. We need more parameters (4th keypoint and possibly the distance of the camera
   from the table) to be more accurate
 - all calculation and image transformation happens on the RPI
    - Advantages:
      - all related transformation logic is kept on the RPI instead of scattered all over the RPI, backend and
      frontend impl. This reduces the need to duplicate the same logic in multiple places. This is less
      error-prone and easier to maintain
    - Downsides:
      - the RPI transforms each image when calibration is configured, which may slightly slow down
      detection and reduce the stream frame rate
 - implementation is a little messy and its API could be cleaned up. for example, there might be
   traces of an unused, user-defined `margin` parameter. The intention with this was to leave
   `margin` pixels of margin around the tray on the calibrated image, but was never implemented.

## RPI 

### Startup

RPI starts up, reads backend address from config, and registers itself to the backend:
 - RPI says `HELLO`
 - backend says `HELLO`
 - backend says `SEND_IDENTIFICATION`
 - RPI responds with identification (MAC address and some other irrelevant stuff)

Backend looks up the detector by its MAC address and check if it's attached to a Location:
 - if attached: 
     - backend sends location_id to RPI (`LOCATION_ID` command) _(unrelated)_
     - backend sends tray kps to RPI (`SET_CALIBRATION_PARAMS` command)
 - if not attached: backend orders RPI to read a QR code of a Location (`READ_QR` command)

### Calibration-related commands:
 - `READ_QR()`: 
    - attempt to read QR code until success, or until a location_id is received from the backend
      (when detector is attached manually on the frontend by a user)
    - when done, call backend endpoints:
       - `AttachByMac(location_id, mac)` _(unrelated)_
       - `UpdateCalibrationQRKeyPoints(location_id, qr_kps)`
 - `SET_CALIBRATION_PARAMS(tray_kps)`:
    - manual calibration, or startup calibration
    - calls `Calibration.configure(tray_kps)`
 - `RECALIBRATE(old_qr_kps, old_tray_kps, new_qr_kps?)`:
    - automatic calibration
    - if new_qr_kps is not given, try to read a QR code with a 5 second timeout. If no valid QR
      code is found before the timeout ends, return with an error. Otherwise, set new_qr_kps to the
      new QR keypoints
    - calls `Calibration.recalibrate(old_qr_kps, new_qr_kps, old_tray_kps)` to get adjusted_tray_kps
    - calls `Calibration.configure(adjusted_tray_kps)`
    - sends the new_qr_kps and adjusted_qr_kps to the backend
 - `GET_CALIBRATION_PREVIEW(tray_kps)`:
    - always uses a new, single-use Calibration instance! 
    - calls `Calibration.configure(tray_kps)`
    - sends a raw image back to the backend
    - sends a calibrated image (using the single-use Calibration instance) back to the backend

### Implementation:
 - singleton Calibration class; all modules which want to use calibrated images (stream, detection,
   snapshot) use the same Calibration instance
 - `cv2.getAffineTransform(...)` takes 2 sets of 3 keypoints and calculates the transformation matrix
   (TFM) that transforms pX in the first set to pX in the second set
 - `cv2.warpAffine(...)` can be used to transform an image using a TFM to an image with the same
   dimensions. Parts of the output image which do not appear (out of bounds) on the input image are
   blacked out
 - aspect ratio of the tray is kept. The aspect ratio of the tray can be calculated from its
   keypoints

#### Calibration API
 - `reset()`: resets the Calibration instance.
 - `configure(tray_kps)`: calculates the TFM that transforms the tray on the image (indicated by
   tray_kps) to cover the entire screen, while keeping the aspect ratio. This TFM will be used to
   transform the camera image.
   Upper left corner of the tray is assigned to (0, 0) on the output image. Leftover rectangular
   space either on the right side or the bottom of the image will be set to black. 
 - `get_instance()`: static function. gets the singleton Calibration instance.
 - `recalibrate(old_qr_kps, new_qr_kps, tray_kps)`: static function. Calculates the TFM that
   transforms old_qr_kps to new_qr_kps. It then uses the applies the TFM on tray_kps to get
   adjusted_tray_kps. It then calls `configure(adjusted_tray_kps)`.
 - `transform(img)`: if the instance is uninitialized or reset, return the raw image. Otherwise,
   apply the TFM on the image to transform the image, and return it

## Backend

### RPI-facing HTTP API:
 - `UpdateCalibrationQRKeyPoints(location_id, qr_kps)`:
    - if no previous tray kps was stored for the Location, it saves the QR kps for the Location
    - if there previously were QR kps and tray kps, the new QR kps are NOT saved (???), and
      `RECALIBRATE` is called on the RPI attached to the location_id

### Frontend-facing HTTP API:
 - `GetInitialCalibrationData(detector_id)`:
    - called when navigating to the Calibration screen
    - if there are tray_kps saved for the Location the Detector is attached to, calls
      `GET_CALIBRATION_PREVIEW` with the saved tray_kps as input
 - `UpdateCalibrationTrayKeyPoints(detector_id, tray_kps)`:
    - called when clicking `[Apply]` on the calibration Screen
    - the tray_kps of the Location the Detector is attached to are updated
    - `SET_CALIBRATION_PARAMS` is called with the tray_kps as input
 - `RequestAutoCalibrationParams(detector_id)`:
    - called when clicking `[Recalibrate]` on the Calibration screen
    - calls `RECALIBRATE` with the stored old_qr_kps and tray_kps, and no new_qr_kps
    - saves the new_qr_kps and adjusted_qr_kps
    - sends adjusted_qr_kps to frontend
 - `RequestCalibrationPreview(detector_id, tray_kps)`:
    - called when clicking `[Preview]` on the Calibration screen
    - calls `GET_CALIBRATION_PREVIEW` with tray_kps as input
    - sends the raw snapshot and calibrated snapshot to the frontend

## Frontend

The frontend interacts with the backend through the DeviceCalibration screen. The tray keypoints
can be modified by the user. The user can toggle between viewing a raw snapshot, and the
calibrated snapshot. The tray keypoints are displayed on the raw snapshot.
The following actions are given:
 - Preview: gets a new raw snapshot and calibrated snapshot from the Detector with the currently
   selected tray_kps. These tray_kps are NOT saved by the RPI or the backend
 - Recalibrate: initiates auto recalibration. When auto recalibration is done, the backend sends
   the adjusted_tray_kps to the frontend, and the frontend requests a Preview with the
   adjusted_tray_kps
 - Apply: manually recalibrates the current Detector with the current tray keypoints
