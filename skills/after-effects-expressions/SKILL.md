---
name: after-effects-expressions
description: Use when the user is working in Adobe After Effects and wants expressions, ExtendScript/JSX automation scripts, or motion design techniques such as wiggle, loops, bounce/overshoot, follow-through, and rigging.
---

# After Effects Expressions & Scripting

Write expressions (per-property JavaScript evaluated every frame) and ExtendScript (`.jsx`) automation for Adobe After Effects.

## Expression basics

- Expression engine: use **JavaScript** (Project Settings → Expressions). Avoid legacy ExtendScript-only syntax.
- The last evaluated line is the property value. Arrays for multi-dimensional properties: `[x, y]`.
- Useful globals: `time`, `value`, `thisComp`, `thisLayer`, `index`, `inPoint`, `outPoint`, `effect("Slider Control")("Slider")`.
- Expose controls with Expression Controls (Slider, Checkbox, Color, Point) so the user can tweak without editing code.

## Go-to expressions

**Wiggle (controllable)**
```js
freq = effect("Freq")("Slider"); amp = effect("Amp")("Slider");
wiggle(freq, amp);
```

**Wiggle only on X**
```js
w = wiggle(3, 40); [w[0], value[1]];
```

**Loop keyframes**
```js
loopOut("cycle");      // also "pingpong", "offset", "continue"
```

**Inertial bounce / overshoot** (put on any keyframed property)
```js
amp = .06; freq = 2.5; decay = 6;
n = 0;
if (numKeys > 0) { n = nearestKey(time).index; if (key(n).time > time) n--; }
if (n == 0) { value; } else {
  t = time - key(n).time;
  v = velocityAtTime(key(n).time - thisComp.frameDuration / 10);
  value + v * amp * Math.sin(freq * t * 2 * Math.PI) / Math.exp(decay * t);
}
```

**Time-based rotation**
```js
time * 90;   // 90°/second
```

**Delay / follow the leader** (child layers trail the layer above)
```js
delay = 0.1;
thisComp.layer(index - 1).transform.position.valueAtTime(time - delay);
```

**Fade in/out by layer duration**
```js
fade = 0.5;
Math.min(linear(time, inPoint, inPoint + fade, 0, 100), linear(time, outPoint - fade, outPoint, 100, 0));
```

**Auto-scale box behind text** (on a shape's Rectangle Size)
```js
r = thisComp.layer("Title").sourceRectAtTime();
pad = 40; [r.width + pad * 2, r.height + pad];
```

**Counter**
```js
Math.round(linear(time, 0, 2, 0, effect("Target")("Slider"))).toLocaleString();
```

**Typewriter** (Source Text)
```js
txt = value; speed = 20;
txt.substr(0, Math.floor((time - inPoint) * speed));
```

**Maintain scale when parented**
```js
s = []; ps = parent.transform.scale.value;
for (i = 0; i < ps.length; i++) s[i] = value[i] * 100 / ps[i];
s;
```

## ExtendScript (.jsx) automation

Run via File → Scripts → Run Script File. Always wrap changes in an undo group.

```js
(function () {
  var comp = app.project.activeItem;
  if (!(comp instanceof CompItem)) { alert("Select a composition."); return; }
  app.beginUndoGroup("Stagger Layers");
  var layers = comp.selectedLayers, offset = 3 * comp.frameDuration;
  for (var i = 0; i < layers.length; i++) layers[i].startTime = i * offset;
  app.endUndoGroup();
})();
```

Other common scripts: batch-rename layers, add markers from a CSV, create text layers from a list, queue renders (`app.project.renderQueue.items.add(comp)`), replace footage across comps.

ExtendScript is ES3: no `let`/`const`, arrow functions, `Array.prototype.forEach`, or template strings.

## Motion design principles to apply

- Ease everything: in the Graph Editor, prefer speed graphs with strong ease-out on entrances (e.g. 0 → 80% influence).
- Overlap and offset: stagger related elements 2–4 frames.
- Anticipation and follow-through: small reverse motion before, overshoot after.
- Use parenting + nulls for rigs; keep expressions referencing layer names stable (rename carefully).
- Precompose repeated elements and drive variants with Essential Graphics properties.
