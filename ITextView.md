**package su.whs.watl.ui**

interface ITextView
* setText(CharSequence text) - set text content 
* setTextSize(float size) - similar to setTextSize(TypedValue.COMPLEX_UNIT_DIP,size)
* setTextSize(int unit, float size) - set base font size
* getOptions - returns [Options](ContentViewOptions) instance