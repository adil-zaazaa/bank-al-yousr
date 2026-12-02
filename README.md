git clone https://github.com/adil-zaazaa/bank-al-yousr.git
cd bank-al-yousr
git rm -r -- .
git restore --staged README.md
git add README.md
git commit -m "Remove all files except README.md"
git push origin main
