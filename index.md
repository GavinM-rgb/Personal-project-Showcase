---
layout: default
title: Blueprint Comparison
---
# Carleton University Library
## An Archaeological Comparison of Three Building Phases
This project examines three blueprints from different periods of the library’s history. The plans are treated as archaeological evidence that shows how the building changed and how people used its spaces.
## Research Question
**How did changes to the library’s design reflect changing needs, technology, and patterns of use?**
## Building Timeline
| Period | Date | Main Features |
|---|---|---|
| Phase 1 | Add date | Original design and early layout |
| Phase 2 | Add date | Renovations or changes to rooms |
| Phase 3 | Add date | Modern layout and new uses |
## Blueprint Evidence
| Feature | Phase 1 | Phase 2 | Phase 3 |
|---|---|---|---|
| Main entrance | Describe it here | Describe it here | Describe it here |
| Study areas | Describe it here | Describe it here | Describe it here |
| Book storage | Describe it here | Describe it here | Describe it here |
| Staff offices | Describe it here | Describe it here | Describe it here |
| Accessibility | Describe it here | Describe it here | Describe it here |
## Blueprint Images
### Phase 1
![First blueprint](assets/images/blueprint-1.jpg)
### Phase 2
![Second blueprint](assets/images/blueprint-2.jpg)
### Phase 3
![Third blueprint](assets/images/blueprint-3.jpg)
## Archaeological Interpretation
The blueprints show that the library changed through several architectural phases. Changes in study areas, storage, entrances, and staff spaces may reflect the growth of the university and changing expectations about how a library should be used.
For example, an increase in study space could suggest that more students used the building. Changes to storage may reflect the development of digital resources and changing collection sizes.
These interpretations should be compared with photographs, renovation records, and other historical sources.
## Conclusion
The three blueprints provide evidence of how the library’s design and use changed over time. They show that buildings can reveal information about society, technology, education, and access.
## Sources
- Add your blueprint sources here.
- Add university archives or library history sources here.
- Add the dates you accessed online sources here.
3. _layouts/default.html
html


<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{{ page.title }} | {{ site.title }}</title>
  <link rel="stylesheet" href="{{ '/assets/style.css' | relative_url }}">
</head>
<body>
  <main>
    {{ content }}
  </main>
</body>
</html>
4. assets/style.css
css


body {
  margin: 0;
  background: #f3f0e8;
  color: #252525;
  font-family: Georgia, serif;
  line-height: 1.6;
}
main {
  max-width: 950px;
  margin: auto;
  padding: 40px 22px;
  background: white;
  min-height: 100vh;
}
h1, h2, h3 {
  color: #17324d;
}
table {
  width: 100%;
  border-collapse: collapse;
  margin: 20px 0;
}
th, td {
  border: 1px solid #b8c2c9;
  padding: 10px;
  vertical-align: top;
}
th {
  background: #dbe8ef;
}
img {
  display: block;
  max-width: 100%;
  margin: 15px auto 35px;
  border: 4px solid #dbe8ef;
  box-shadow: 0 3px 10px #aaa;
}
blockquote {
  border-left: 5px solid #d19a35;
  padding-left: 15px;
  font-style: italic;
}
