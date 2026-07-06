

git add dev26/index.html
git commit -m "Update dev26 index.html"
git push origin main


## Local Testing

To view the pages locally (and ensure directory index resolution like `/holder/` works correctly without showing an OS file list), you can spin up a local web server in this directory:

```bash
cd /Users/mac/code/-admin/tom9000.github.io/dev26 && python3 -m http.server 3050
```

Then open your browser to [http://localhost:3050](http://localhost:3050).


