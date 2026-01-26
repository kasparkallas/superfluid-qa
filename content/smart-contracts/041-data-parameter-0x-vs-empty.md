---
id: "1076146855890661559"
title: "Data parameter should be empty string not '0x'"
date: 2023-02-17
category: smart-contracts
tags: [userData, data-parameter, encoding, empty-bytes]
asker: matematik15
answered_by: matematik15
is_team_answer: false
resolved: true
---

## Question

I was having issues with passing the data parameter.

## Answer

**Self-answered by: matematik15**

Axe was able to help me through DMs, thanks for that again. In case anyone was wondering, I was passing "0x" as the data parameter when in fact this should be "" (empty string).

## Follow-up

When passing empty bytes as a data/userData parameter, use an empty string `""` rather than the string `"0x"`. The string "0x" gets encoded as bytes, whereas an empty string properly represents empty bytes.
