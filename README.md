# Yearbook Photo Editor

## Project Purpose

Our editor helps school yearbook teams turn ordinary photos into edited yearbook portraits.

## Four Edits

1. Resize – Changes the width of the image.
2. Grayscale – Makes the image black and white.
3. Caption – Adds text to the image.
4. Brightness – Makes the image brighter or darker.

## Adjustable Settings

The user can change the image width, caption text and brightness level.

## Preset

The yearbook preset combines three edits in this order:

Resize → Grayscale → Caption.

## Setup Instructions

1. Install Python.
2. Install OpenCV using `pip install opencv-python`.
3. Run the program using `python main.py`.
4. Enter the image filename.
5. Choose an edit from the menu.
6. Preview or save the edited image.

The original image is protected because the edited images are saved in the outputs folder.

## Test Results

| Test | Expected result | Initial test result |
|---|---|---|
| Portrait preset | Three edits applied | Preset completed and output saved |
| Landscape photo | Four edits work | Four edited files saved |
| Different settings | Different brightness levels | Brightness difference confirmed |
| Missing image | Error and retry | Passed |
| Invalid choice | Error and retry | Passed |

Final visual checks will be completed by the team.

## Team Contributions

- [Name 1]: Resize and grayscale.
- [Name 2]: Caption and brightness.
- [Name 3]: Menu, preset and saving.
- [Name 4]: Testing and README.

## Conclusion

Our project makes editing yearbook photos easier and faster. Users can combine different edits and save their work without changing the original image.

## References

https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html

https://scikit-image.org/docs/stable/api/skimage.data.html

Sample images: scikit-image astronaut and rocket sample photos.
