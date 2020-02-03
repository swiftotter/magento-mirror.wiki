```
cd {magento repo root}
rm -rf * .ht*
tar xvf --strip-components=1 {new release tarball}
git add -A .
git commit -m "Import Magento Release {version number}"
git tag {version number}
git push origin {branch} {version number}
```