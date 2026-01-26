---
id: "1120350271202136086"
title: "Widget import error - use relative path to node_modules"
date: 2023-06-19
category: sdk
tags: [widget, import, node_modules, error, tokenlist]
asker: aniruddha
answered_by: brunoeleodoro
is_team_answer: false
resolved: true
---

## Question

How to fix this issue?

[Screenshot showing import error with widget and tokenlist]

## Answer

**Answered by: Fran | Superfluid**

Hey Aniruddha 👋

Kinda hard to debug. What are you trying to do?

**Answered by: brunoeleodoro**

Can you try to import the widget like this?

```javascript
import tokenList from '../../../node_modules/@superfluid-finance/tokenlist';
import SuperfluidWidget from '../../../node_modules/@superfluid-finance/widget';
```

**imthatcarlos confirmed:** Can confirm this works, I had the same import error.

**imthatcarlos:** Thanks @Bruno | Bounty Hunter 🙏  we are looking good.

**Answered by: Vijay**

Hey, is this the same issue? Let us know if the solution threaded applies to you [link to thread]

## Follow-up

**Widget import issues - two solutions:**

**Solution 1: Explicit node_modules path (works):**
```javascript
import tokenList from '../../../node_modules/@superfluid-finance/tokenlist';
import SuperfluidWidget from '../../../node_modules/@superfluid-finance/widget';
```

**Solution 2: Standard import (should work but sometimes doesn't):**
```javascript
import tokenList from '@superfluid-finance/tokenlist';
import SuperfluidWidget from '@superfluid-finance/widget';
```

**Why the issue occurs:**
- Module resolution problems in some build configurations
- Particularly common with certain bundlers/frameworks
- Explicit path bypasses module resolution

**Best practice:**
- Try standard import first
- If it fails, use explicit node_modules path
- Report the issue with your build configuration for potential fix

This is a build tooling issue, not a Superfluid-specific problem, but the workaround is reliable.
