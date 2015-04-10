# Quick Sample

first, copy required rules from repository to assets folder

next, set use PatternsLoader.getInstance() for load rules into HyphenPattern

("en_us.hyphen.dat" - full filename of rules)

<pre>
  TextViewEx tv = findViewById(R.id.id_of_your_textviewex);

  HyphenPattern pat = PatternsLoader.getInstance(this).getHyphenPatternAssets("en_us.hyphen.dat");
</pre>

and set HyphenLineBreaker instance for TextViewEx 

<pre>
  tv.getOptions().setLineBreaker(HyphenLineBreaker.getInstance(pat));
</pre>