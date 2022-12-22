# How to deploy bun react app to netlify

Hi! This is an answer to this https://stackoverflow.com/q/74253280/74167 stack overflow question about how you can actually deploy react app that you create with `bun crate app`. Bun doesn't support production builds yet, but you can still use bun to get better install times.

BTW you are still using node installed on netlify while you are building it on CI, but that could be improved with later versions of Bun once `bun --bun react-scripts build` and `bun --bun vite build` commands will be supported by bun.

You heard it right! This repo showcases how to use both `react-scripts` (of create react app, or CRA fame) and `vite` (of everything else fame?)

- https://github.com/JLarky/bun-netlify/tree/vite
- https://github.com/JLarky/bun-netlify/tree/main

Both apps are deployed:

- https://vite--bun-netlify.netlify.app/
- https://bun-netlify.netlify.app/

building with Bun is pretty quick BTW!

<img width="915" alt="image" src="https://user-images.githubusercontent.com/7026/209063294-fc2cf193-3fd2-418b-84d6-c9eea7f945f1.png">

https://twitter.com/ParasocialFix/status/1605744047213027329