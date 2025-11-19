# Welcome
HTML Template for STF System

## How to use HTML Template for STF System
Copy files 
- css/
- js/
- public/
- index.html


### Run both Gulp and Tailwind watch simultaneously
```
npm run dev
```
or
```
npm start
```

###  Hot reload anhd build tempalte
```
npx gulp

```

## Tailwind CSS Build
Only run at version ^3.4.18

init
```
npm install -D tailwindcss@3 postcss autoprefixer
npx tailwindcss init
```
run build
```
npm run build
npm run watch
```
input css: css/tailwind.css
output css: css/tailwind-output.css

## Github
```
echo "# html-stf-systerm" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/coderThanh/html-stf-systerm.git
git push -u origin main
```