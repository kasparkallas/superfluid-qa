---
id: "1095324606287577149"
title: "Flutter integration - use ethers.js or wait for plugin"
date: 2023-04-11
category: sdk
tags: [Flutter, mobile, ethers.js, plugin, SDK]
asker: rohitgowlapalli
answered_by: Sam F
is_team_answer: false
resolved: true
---

## Question

We are working on a Flutter application and we aim to use Superfluid in it, but all the support on the official website uses JavaScript and is made for MERN applications. When we actually put `"superfluid: ^0.0.1"` into the dependencies in pubspec.yaml file and when we run `flutter pub get`, we are getting an error that such dependency doesn't exist.

Can someone help us? We are building for mobile applications. Does it still work for mobile applications?

## Answer

**Answered by: Sam F**

Yes absolutely [you can use Superfluid with smart contracts].

And I'm a bit less familiar with Flutter, but if you're building for the web, you can use the SDK in any JavaScript/TypeScript environment. They're optimized for React, but will work in any backend for sure (and likely within Flutter as I believe it takes some inspiration from React).

Check them out here: https://docs.superfluid.finance/superfluid/developers/constant-flow-agreement-cfa/cfa-operations

**After researching Flutter:**

Ok - so I just did a bit of research on Flutter & plugins.

It looks like we'll need to create a Flutter plugin and figure out how to push it to pub.dev. So short answer is that, right now, the SDK isn't supported for Flutter apps (we'll work on this though over the next 1-2 weeks tops).

For now, here's what I would suggest:
1) **Use ethers.js**: https://pub.dev/packages/web3dart (this is the Flutter equivalent of ethers)
2) **Use smart contracts directly**: You can call Superfluid functions directly from smart contracts and interact with those contracts from Flutter

Start here and let us know how that goes!! That should get you going.

## Follow-up

Flutter/Dart SDK for Superfluid doesn't exist yet (as of April 2023). Workarounds:
1. Use **web3dart** (Flutter's ethers.js equivalent) to interact with Superfluid contracts directly
2. Write smart contracts that handle Superfluid operations and call those from Flutter
3. Wait for official Flutter plugin (planned for development)
