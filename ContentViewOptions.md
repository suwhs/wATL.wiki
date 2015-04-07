#class ContentView.Options

# Methods:

Options() - default constructor

# setLineBreaker([LineBreaker](LineBreaker) lineBreaker) 

# setLineSpacingAdd(int value) 
add line spacing

# setLineSpacingMultiplier(float mult)
set line spacing multiplier (default 1.0f)

# setImagePlacementHandler([ImagePlacementHandler|(ImagePlacementHandler) handler)
set implementation to solve - which of images needs to be wrapped, calculate it's scaling factors and etc.

# setReflowQuantize(int milliseconds)
layout calculation running in background thread. So, if layout calculation are longer, than _milliseconds_ - thread will notify listener (usually TextViewEx instance) to accumulated height and calculated for this moment lines. Widget may start painting, and can cancels calculating or set geometry for next portion of layout 

# setJustification(boolean value) 
enable/disable justification

# setDrawablePaddings(int left, int top, int right, int bottom)
set default paddings for images/media in text

# setEmptyLineHeightLimit(int limit) 
set maximum line height for empty lines

# setEmptyLinesThreshold(int treshold)
if **filterEmptyLines** enabled - will skip empty lines, if current paragraph contains less than _threshold_ lines

