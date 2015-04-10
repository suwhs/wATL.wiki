#wATL Library for Android

[Online Demo (via appetize.io)](https://appetize.io/app/3tcue9p594yzm7z1dap0md41tc)

Set of classes inherited from android.widget.TextView with additional capabilites:

* supports Spanned text (formatted text)
* full text justification (typographic aligment)
* selection/highlight supports 
* multi-column text supports
* image wrapping (like HTML image-wrap with align="right|left" attribute)

# Classes:

* [TextViewWS (extends TextView)](TextViewWS) - base class for handling selection mode and cursor drawing
* [TextViewEx (extends TextViewWS)](TextViewEx) - similar to TextView, but supports full text justification
* [TextLayout](TextLayout) - complex class, using for split formatted text to lines, handle images, and painting result on [Canvas](http://developer.android.com/reference/android/graphics/Canvas.html)
* [ContentView](ContentView) - interface for implement callbacks for [TextLayout](TextLayout) and contains inner class [Options](ContentViewOptions) - calculating/rendering configurable parameters
* [ContentView.Options](ContentViewOptions) - configurable paramters for widgets, that implements [ContentView](ContentView) interface
* [MultiColumnTextViewEx](MultiColumnTextViewEx) - see class name. AFAIR, this class has good example of [TextLayout](TextLayout) _complex layout calculating_ capability.
* [HyphenLineBreaker](HyphenLineBreaker) - implementation of [LineBreaker](LineBreaker) with support hypenation using precalculated patterns

# Frequently Asked Questions
**none yet**