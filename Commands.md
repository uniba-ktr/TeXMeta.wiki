## For Pictures

### Location of Picture Files

All pictures must reside in either of the following three directories

  - `images`
  - `\meta/config/images/`
  - `\meta/images/`

### Integrating One Picture

Use the command `\image{#1}{#2}{#3}{#4}`, where

  - `#1` defines the width of your picture in the output file
  - `#2` is the name of the picture file to include
  - `#3` is the caption, which is written below the picture
  - `#4` is the label to reference the picture in the text

### Integrating Two Pictures

Use the command `\twofigures{#1}{#2}{#3}{#4}{#5}{#6}{#7}{#8}{#9}` to include two pictures side-by-side, where

  - `#1` defines the relative width of both pictures, at most `0.5`
  - `#2` is the name of the first picture file to include
  - `#3` is the caption, which is written below the first picture
  - `#4` is the label to reference the first picture in the text
  - `#5` is the name of the second picture file to include
  - `#6` is the caption, which is written below the second picture
  - `#7` is the label to reference the second picture in the text
  - `#8` is the caption, which is written below both pictures
  - `#9` is the label to reference the both pictures in the text

## For Graphics

### Location of Graphic Files

All graphics must reside in either of the following two directories

  - `graphic/`
  - `\meta/exampleGraphic`

### Integrating and Scaling a Graphic

Use the command `\scaletikzimage{#1}{#2}{#3}{#4}`, where

  - `#1` is the name of the graphic file to include
  - `#2` is the caption, which is written below the graphic
  - `#3` is the label to reference the graphic in the text
  - `#4` defines scale factor of the graphic in the output file
