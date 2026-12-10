---
layout: quote
---

# Quick Reference: Dictionaries (1/3)

<table>
  <thead>
    <tr><th>Concept</th><th>Example</th></tr>
  </thead>
  <tbody>
    <tr v-click><td>Create dictionary</td><td><code>d = {"key": "value"}</code></td></tr>
    <tr v-click><td>Empty dictionary</td><td><code>d = {}</code></td></tr>
    <tr v-click><td>Get value</td><td><code>d["key"]</code></td></tr>
    <tr v-click><td>Add / update value</td><td><code>d["key"] = "new value"</code></td></tr>
    <tr v-click><td>Remove key</td><td><code>del d["key"]</code></td></tr>
  </tbody>
</table>


---
layout: quote
---

# Quick Reference: Dictionaries (2/3)

<table>
  <thead>
    <tr><th>Concept</th><th>Example</th></tr>
  </thead>
  <tbody>
    <tr v-click><td>Remove and return</td><td><code>d.pop("key")</code></td></tr>
    <tr v-click><td>Check if key exists</td><td><code>if "key" in d:</code></td></tr>
    <tr v-click><td>Loop through keys</td><td><code>for key in d:</code></td></tr>
    <tr v-click><td>Loop keys + values</td><td><code>for key, val in d.items():</code></td></tr>
    <tr v-click><td>Nested dictionary</td><td><code>d["person"]["name"]</code></td></tr>
  </tbody>
</table>


---
layout: quote
---

# Quick Reference: Dictionaries (3/3)

<table>
  <thead>
    <tr><th>Concept</th><th>Example</th></tr>
  </thead>
  <tbody>
    <tr v-click><td>Length</td><td><code>len(d)</code></td></tr>
    <tr v-click><td>List comprehension</td><td><code>[expr for x in iterable]</code></td></tr>
    <tr v-click><td>Filtered comprehension</td><td><code>[expr for x in iterable if condition]</code></td></tr>
    <tr v-click><td>Dict comprehension</td><td><code>{k: v for k, v in iterable}</code></td></tr>
    <tr v-click><td>Ternary expression</td><td><code>value_if_true if condition else value_if_false</code></td></tr>
  </tbody>
</table>


---
layout: quote
---

# When to use comprehensions

<v-clicks>

- ✅ Simple transformations and filters
- ✅ When the expression fits on one readable line
- ❌ Complex logic with multiple conditions → use a regular loop
- ❌ When readability suffers → clarity beats cleverness

</v-clicks>
