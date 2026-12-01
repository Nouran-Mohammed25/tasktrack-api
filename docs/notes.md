    # Technical Notes

## Biggest Docker Problem and How I Solved It
Initially, running the `docker build` command worked but resulted in a warning:
"No output specified with docker-container driver", meaning the image stayed
in the build cache and was not available locally. I solved this by adding
the `--load` flag to the build command: `docker build --load -t tasktrack-api .`,
which loaded the image into the local Docker engine. I also used a multi-stage
build to ensure a smaller final image.

## Most Important Git/GitHub Lesson
I learned that meaningful commit messages and a clean `.gitignore` are critical.
At first, Git was tracking the `node_modules` folder, causing hundreds of
warnings. I learned how to use `git rm -r --cached .` combined with a correct
`.gitignore` to untrack unnecessary files and keep the repository clean and
professional.

##  Deployment Challenges (Assignment 3)

While working on the VPS deployment, I faced a couple of challenges:

1. Finding a suitable VPS: The recommended provider (Claw Cloud) was shut down I tried other providers like Oracle Cloud and Database Mart but they required credit cards that kept getting rejected or didn't offer a smooth free trial for students.
2. Solution: I found iximiuz Labs which provides a free Linux sandbox with Docker already installed and accessible right from the browser.
3. Port Exposure: When trying to expose the port to the browser I got a few errors. However I verified that the container was working perfectly by using the curl http://docker-01:3000 command inside the terminal which returned a successful JSON response {"status":"ok"}. This proved the deployment was successful even without opening it in a normal browser tab.
