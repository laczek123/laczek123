git checkout fix/add-docs
mkdir docs
# Przenieś pliki; dopasuj listę do własnej zawartości repo
for f in _config.yml index.md index.html assets _layouts _includes images css js; do
  if [ -e "$f" ]; then
    git mv "$f" docs/
  fi
done
git add docs/
git commit -m "Move site files to docs for GitHub Pages build"
git push
