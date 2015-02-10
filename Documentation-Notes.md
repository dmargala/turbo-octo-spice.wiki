I've already been using Doxygen locally so clean that up first:

```
cd html
rm -r *
```

Go to project's settings page on GitHub and run the Auto website generator tool.

Checkout `gh-pages` branch into html dir:

```
git clone --single-branch --branch gh-pages git@github.com:dmargala/turbo-octo-spice.git .
```

Run Doxygen:

```
cd ..
doxygen Doxyfile
```

Add `.nojekyll` file, add generated documentation, and push contents to GitHub:

```
cd html
touch .nojekyll
git add *
git commit -m "replace default page with Doxygen generated content"
git push
```