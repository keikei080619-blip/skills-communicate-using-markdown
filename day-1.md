# Daily Learning
## Morning Planning
- [ ] Check out the [github blog](https://github.blog/)
- [ ] Learn about [GitHub Pages](https://skills.github.com/)
- [ ] Convert my first blog post into an actual webpage.
## Review
< img alt="Mona the Octocat" src="https://octodex.github.com/images/original.png" width="200" align="right">
Convert an image or video from dark mode to light mode using [ffmpeg](https://www.ffmpeg.org/)

```bash
ffmpeg -i input.mp4 -vf "negate,hue=180,eq=contrast=1.2:saturation=1.1" output.mp4
```
