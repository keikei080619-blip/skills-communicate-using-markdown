# Daily Learning
## Morning Planning
- [ ] Check out the [github blog](https://github.blog/)
- [ ] Learn about [GitHub Pages](https://skills.github.com/)
- [ ] Convert my first blog post into an actual webpage.

## Review
Convert an image or video from dark mode to light mode to light mode

'''bash
ffmpeg -i input.mp4 -vf "negate,hue=180,eq=contrast=1.2:sat=1.5"
