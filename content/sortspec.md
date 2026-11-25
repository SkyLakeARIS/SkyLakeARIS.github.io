---
title: "옵시디언 파일 정렬 설정"
description: ""
date: "1970-01-01T00:00:00+09:00"
draft: true
hidden: true
sorting-spec: |
  target-folder: /
  /:files
   > a-z by-metadata: date
  /folders
   < a-z
  /--hide: sortspec.md

  target-folder: /*
  /:files
   > a-z by-metadata: date
  /folders
   < a-z
---
