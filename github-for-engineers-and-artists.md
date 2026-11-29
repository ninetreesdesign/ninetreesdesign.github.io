---
layout: default
title: GitHub for Engineers and Artists
description: Practical notes on sharing engineering and creative projects with GitHub, with references and a path from project files to browser demonstrations.
---

GitHub can hold the files behind a project and publish a web page that explains it. Start small: say what the project does, include the files someone needs, and show one working example. Keep source material in the repository; use GitHub Pages for a readable guide or a demonstration that runs in the browser.

## What belongs where?

| Destination | Useful material |
| --- | --- |
| Repository | Source code, design files, project notes and instructions |
| README | What the project does, a screenshot, how to start and where to get help |
| GitHub Pages | Tutorials, references, worked examples and interactive demonstrations |
| Blog or LinkedIn | The story, a result or an announcement, linking to the maintained project |

Engineers might start with a calculation, a small instrument or a design example. Artists might start with a generative sketch, an interactive score or a visual study.

## First project checklist

1. Pick a small project and gather the files needed to explain or reproduce it. You can [add files in the browser](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository) without installing anything (up to 25 MiB per file this way).
2. Write a [README](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes): purpose, inputs, expected result, setup, limitations and an example.
3. Add a screenshot or sample output so a visitor can judge whether the project is useful.
4. Decide what others may reuse. Code usually takes a software license ([choosealicense.com](https://choosealicense.com/)); images, music and writing often suit a [Creative Commons](https://creativecommons.org/choose/) license. Mark your own material and third-party material separately. GitHub explains the options in [Licensing a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository).
5. Add an entry file (`index.html`, `index.md` or `README.md`) and choose the [publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) in the repository settings.
6. Check the published page itself: text, navigation, images and downloads.

## Worked example: a calculator in one file

A browser tool can be a single HTML file. This voltage divider calculator needs no build step or application server:

[Try the voltage divider](examples/divider/) · [view the source](examples/divider/source.txt)

Try 5 V with R1 = 10,000 Ω and R2 = 10,000 Ω. The expected output is 2.500 V. Then try 12 V with R1 = 3,000 Ω and R2 = 1,000 Ω: the result is 3.000 V. Clear an input or enter a negative resistance to see “check inputs”. A zero-ohm resistor is permitted if the other resistor is positive; two zero-ohm resistors are invalid.

This is an ideal, unloaded divider: it ignores resistor tolerance, output loading and power ratings. Use it to demonstrate a browser tool, then check those constraints for a real circuit.

The core is one function:

```js
function divider(vin, r1, r2) {
  if (![vin, r1, r2].every(Number.isFinite) || r1 < 0 || r2 < 0 || !Number.isFinite(r1 + r2) || r1 + r2 === 0) return NaN;
  return vin * r2 / (r1 + r2);
}
```

To publish your own:

1. [Open the calculator source](examples/divider/source.txt), save it as `index.html` and open that file in your browser. Try the sample inputs above. Change the default input values in the file, save it and reload to see your change.
2. For GitHub Pages, save the file as `examples/<name>/index.html` in a Pages repository.
3. Commit and push the file to the configured publishing branch, or upload and commit through GitHub’s browser editor. GitHub rebuilds the site; changes [can take up to 10 minutes](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) to appear.
4. Open `https://<user>.github.io/examples/<name>/` (or `https://<user>.github.io/<repo>/examples/<name>/` for a project repository) and test it with expected values, blanks, negative resistance and two zero resistors.

The same pattern works for art: replace the form with a `<canvas>` and a drawing loop, and the page becomes a live sketch.

## Can a page run an app?

Pages serves static files: HTML, CSS, JavaScript, images and downloads. It [does not run server-side languages](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) such as PHP, Ruby or Python. A calculator or generative drawing that runs in the visitor’s browser fits well. An app that needs a Python server or a database needs a separate host; the Pages site can explain it and link to it, or offer it as a download.

## Limits for large projects

- A published site may be [no larger than 1 GB](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits), with a soft bandwidth limit of 100 GB a month.
- Large design files, renders and audio don’t belong in ordinary Git history. Keep them in the repository with [Git Large File Storage](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage) (which Pages can’t serve) or attach them to a release download, and link to them from the page.
- A standard personal Pages site is [publicly available on the internet](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) even if its repository is private (publishing from a private repository needs a paid plan). Publish nothing you wouldn’t post openly.

## More

- [Web Apps](apps/) — descriptions and links to try the browser tools.
- Full collection and downloads: [ninetrees.com/apps](https://ninetrees.com/apps)
- [What is GitHub Pages?](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
- [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
- [About GitHub Pages and Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/about-github-pages-and-jekyll) (how Markdown pages like this one are turned into HTML)
