---
# An album holds no text: its title, then the pictures, each with its caption if it has one.
# Leave the year out of the title: "Sri Lanka: November", not "November 2026".
title: "{{ replace .File.ContentBaseName "-" " " | humanize }}"
date: {{ .Date }}
# cover: picture.jpg             # optional: the first picture is used when this is left out
# order: name                    # optional: sort by file name instead of by the time taken
# photos:                        # optional: captions, matched by file name
#   - file: picture.jpg
#     caption: ""
draft: true
---
