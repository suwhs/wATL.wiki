**package su.whs.watl.ui.TextViewEx**

inherited from [TextViewWS](TextViewWS)

implements interface [ITextView](ITextView)

similar to android.widget.TextView, but contains additional methods

* getOptions() - returns ContentView.[Options](ContentViewOptions) instance to control justification and other text layout params

* getTextLayout - returns underlying [TextLayout](TextLayout) instance

* setText(CharSequence text) - if text is not instance of Spanned - wrap text with SpannableStringBuilder and creates [TextLayout](TextLayout) for dealing with text. 
