## err spelling
```html
<!-- 以下是后端传回的html样式 -->
<div class="es-tag">
    <li class="es-tag-li">单词拼写错误</li>
</div>
<div class="es-word">
    <span class="es-origin-line"><span class="es-origin-word">efficiant</span></span>
    <img src="/static/img/array.png" style="width:40px;">
    <span class="es-now-word">efficient</span>
</div>
<div class="es-example">One cares about making the process repeatable and <span class="es-example-word">efficient</span></div>
```

## err grammar
```html
<!-- 以下是后端传回的html样式 -->
<div class="eg-tag">
    <li class="eg-tag-li">词组搭配错误</li>
</div>
<div class="eg-grammar">
    <span class="eg-origin-line"><span class="eg-origin-grammar">convenient for</span></span>
    <img src="/static/img/array.png" style="width:40px;">
    <span class="eg-now-grammar">convenient to</span>
</div>
<div class="eg-origin-example">A <span class="eg-origin-example-grammar">convenient</span> time <span class="eg-origin-example-grammar">for</span> receive guests.</div>
<div class="eg-origin-exp">suitable for your purpose and needs and causing xxx</div>
<div class="eg-example-tag">examples</div>
<div class="eg-example">
    <span>This place is close and <span class="eg-example-grammar">convenient to</span> the street car</span>
</div>
```

## err semantic
```html
<!-- 以下是后端传回的html样式 -->
<div class="ese-tag">
    <li class="ese-tag-li">知识性错误</li>
</div>
<div class="ese-exp">整句话无语法性错误，但语义有知识性错误</div>
<div class="ese-origin">The <span class="ese-origin-semantic">Imperial Palace</span> has a long history originated in <span class="ese-origin-line">Qing</span> Dynasty</div>
<div class="ese-now-semantic">The Imperial Palace has a long history originated in Ming Dynasty</div>
```

## sug spelling
```html
<!-- 以下是后端传回的html样式 -->
<div class="ss-tag">
    <li class="ss-tag-li">单词拼写错误</li>
</div>
<div class="ss-word">
    <span class="ss-origin-line"><span class="ss-origin-word">efficiant</span></span>
    <img src="/static/img/array.png" style="width:40px;">
    <span class="ss-now-word">efficient</span>
</div>
<div class="ss-example">One cares about making the process repeatable and <span class="ss-example-word">efficient</span></div>
```

## sug grammar
```html
<!-- 以下是后端传回的html样式 -->
<div class="sg-tag">
    <li class="sg-tag-li">词组搭配错误</li>
</div>
<div class="sg-grammar">
    <span class="sg-origin-line"><span class="sg-origin-grammar">convenient for</span></span>
    <img src="/static/img/array.png" style="width:40px;">
    <span class="sg-now-grammar">convenient to</span>
</div>
<div class="sg-origin-example">A <span class="sg-origin-example-grammar">convenient</span> time <span class="sg-origin-example-grammar">for</span> receive guests.</div>
<div class="sg-origin-exp">suitable for your purpose and needs and causing xxx</div>
<div class="sg-example-tag">examples</div>
<div class="sg-example">
    <span>This place is close and <span class="sg-example-grammar">convenient to</span> the street car</span>
</div>
```

## sug semantic
```html
<!-- 以下是后端传回的html样式 -->
<div class="sse-tag">
    <li class="sse-tag-li">知识性错误</li>
</div>
<div class="sse-exp">整句话无语法性错误，但语义有知识性错误</div>
<div class="sse-origin">The <span class="sse-origin-semantic">Imperial Palace</span> has a long history originated in <span class="sse-origin-line">Qing</span> Dynasty</div>
<div class="sse-now-semantic">The Imperial Palace has a long history originated in Ming Dynasty</div>
```

## sug structure
```html
<!-- 以下是后端传回的html样式 -->
<div class="sst-tag" >
    <li class="sst-tag-li">句式结构错误</li>
</div>
<div class="sst-exp">从句式结构考虑，整句话有累赘错误</div>
<div class="sst-origin">The <span class="sst-origin-word">Imperial Palace</span> has a long history originated in Dynasty</div>
<div class="sst-now">The Imperial Palace has a long history originated in Ming Dynasty</div>
```