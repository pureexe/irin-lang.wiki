#IRIN LANG
Chatter bot is a program that performs interactive dialogue with users. Nowadays, we develop chatter bot by using AIML. AIML use syntax like XML by using opening tag and closing tag that make code be harder to read and so long.

``` xml
<aiml version="1.0">
<category>
  <pattern>SORRY</pattern>
    <template>
      <random>
        <li>Please don't apologize.</li>
        <li>Apologies are not necessary.</li>
        <li>I've told you that apologies are not required.</li>
        <li>It did not bother me. Please continue.</li>
      </random>
    </template>
</category>
```

So, I just create "Indent to Recognize for Intelligent Natural language" (IRIN) to help developer implement chatterbot easier than AIML.

``` text
sorry
  Please don't apologize.
  Apologies are not necessary.
  I've told you that apologies are not required.
  It did not bother me. Please continue.
```





