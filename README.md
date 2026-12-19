# glowcode.

a personal collection of copy-and-paste jcink templates.

## threads

### compact thread

use `<glow-thread>` for the thin sidebar or `<glow-thread wide>` for the wide sidebar.

```html
[dohtml]<link href="https://dainaetos.github.io/glowcode/threads.css" rel="stylesheet">

<glow-thread>
<glow-gif><img src="GIF URL"></glow-gif>
<glow-reply>

post goes here

</glow-reply>
<glow-tags><t>reaction tag</t><t>reaction tag</t></glow-tags>
</glow-thread>[/dohtml]
```

### customization

| setting | opening tag |
| --- | --- |
| thin sidebar | `<glow-thread>` |
| wide sidebar | `<glow-thread wide>` |
| gif width | `<glow-thread style="--gif-width:150px;">` |
| blockquote accent | `<glow-thread style="--quote-height:30%;">` |
| accent color | `<glow-thread style="--accent:#9e9bc6;">` |
| background | `<glow-thread style="--background:#e8e4e6;">` |

### reaction tags

place each reaction inside its own tag. hashtags and spacing are automatic.

```html
<glow-tags><t>reaction one</t><t>reaction two</t></glow-tags>
```
