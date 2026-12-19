# glowcode
a personal collection of copy-and-paste jcink templates.
threads
compact thread
a soft pinkish-grey container, tilted reaction gif, blockquote border and reaction hashtags.

use the code below for the thin sidebar. replace <glow-thread> with <glow-thread wide> for the wide sidebar.
[dohtml]<link href="https://dainaetos.github.io/glowcode/threads.css" rel="stylesheet">

<glow-thread>
<glow-gif><img src="GIF URL"></glow-gif>
<glow-reply>

post goes here

</glow-reply>
<glow-tags><t>reaction tag</t><t>reaction tag</t></glow-tags>
</glow-thread>[/dohtml]
replace the gif url and post text. each reaction tag goes inside its own <t>...</t> — hashtags and spacing are added automatically. add or remove tags as needed.

use <b>...</b> for bold dialogue and <i>...</i> for italics.
optional customizations
replace the opening <glow-thread> tag with one of these:
setting	opening tag
thin sidebar (default)	<glow-thread>
wide sidebar	<glow-thread wide>
smaller gif	"<glow-thread style=""--gif-width:150px;"">"
30% quote accent	"<glow-thread style=""--quote-height:30%;"">"
different accent	"<glow-thread style=""--accent:#9e9bc6;"">"
different background	"<glow-thread style=""--background:#e8e4e6;"">"
combine settings in the same opening tag:
<glow-thread wide style="--gif-width:200px;--quote-height:30%;">
quick notes
- gif height adjusts automatically; the default width is 250px.
- the quote accent covers 50% of the reply height by default.
- keep the closing tag as </glow-thread>, even with the wide sidebar.
- if a newly deployed stylesheet looks outdated, try a hard refresh (Ctrl + F5).
