---
title: "{{ replace .Name "-" " " | title }}"
type: "book"
date: {{ .Date }}
publisher: ""
hacker:
    - ""
print_isbn13: 
published_on: {{ .Date }}
category: ""
length: ""
released: ""
book_link: ""
amazon: ""
--- 

<!-- Cover: place the book cover at assets/book/{print_isbn13}.jpg (or .png/.gif/.webp).
The theme serves it locally for the book page and og:image; no imageUrl frontmatter needed. -->
