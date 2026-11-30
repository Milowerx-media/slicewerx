# Slicerwerx

A browser app for checking how big a 3D print will really be. Open an STL, resize it, see it on a life-size hand, and download it resized and ready for your slicer. It is one HTML file with no installs: open `index.html` or visit the live site.

**Live site:** https://milowerx-media.github.io/slicewerx/

## What's new in v1.0

- **Open any STL**, binary or text, with the button or by dropping it on the view. A sample chess pawn loads at the start.
- **Resize** with the scale slider, or type an exact X, Y or Z size in millimetres. The other sides follow so proportions stay locked.
- **Life-size hand.** The model sits on a 3D hand on a cutting-mat grid with 10 mm squares. Pick Small, Medium or Large, or type your own hand length (wrist crease to middle fingertip). Place the model on the palm or beside the hand, and show a bank card for a second reference.
- **Measurements on the model.** Orange labels show X, Y and Z in mm, plus solid volume and a rough PLA weight at 100% infill.
- **Download resized STL.** Saves the model at the size and orientation shown, in millimetres, flat on the bed. The file name includes the new size.
- **Slicer percentage.** If you'd rather scale in Cura, PrusaSlicer, Bambu Studio or Orca, the app tells you the exact percentage to type.
- **Turn on X, Y or Z** in 90° steps, with Z up like a print bed.
- File units can be millimetres, centimetres or inches.

## How to use

1. Open your STL.
2. Set your hand size once (it is remembered).
3. Drag the scale slider or type a size until it looks right in your hand.
4. Press **Download resized STL** and open the file in your slicer.

Drag to orbit, pinch or scroll to zoom. Top, Side and 3D buttons reset the view.

## Notes

- The hand is a simple shape with average adult proportions, made to judge size, not a detailed model.
- Weight is for a solid print. Real prints with infill weigh less.
