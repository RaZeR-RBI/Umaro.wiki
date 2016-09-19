# Importing
* Image (.png, .jpg, .gif)
* XML
* Plain Text

# Exporting
* XML
* Plain Text

# XML format description
_Source file: XMLFormatter.cs_

Each animation corresponds to "Animation" node. It has two sub-nodes - Name and Frames.

"Frames" node contains a collection of "Frame" node, which has sub-nodes "X", "Y", "Width", "Height" and "Delay".

# Plain Text format description
_Source file: PlainTextFormatter.cs_

In order to process this type of file, you must read it line-by-line.

Each new animation starts with line "Animation [name]", followed by series of frames, described in format "Frame [X],[Y],[Width],[Height] [Delay]".