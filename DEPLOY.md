# Деплой сайта CheckRKNTools на GitHub Pages

Сайт статический (HTML/CSS/JS). Ниже — как выложить его рядом с репозиторием https://github.com/Trytonottry/CheckRKNTools

## Вариант A (рекомендуется): папка docs/ + Actions

1. Скопируйте содержимое этой папки сайта в docs/ репозитория CheckRKNTools:

git clone https://github.com/Trytonottry/CheckRKNTools.git
cd CheckRKNTools
mkdir -p docs
cp -r /path/to/checkrkntools-site/* docs/
mkdir -p .github/workflows
mv docs/.github/workflows/pages.yml .github/workflows/
rm -rf docs/.github

2. Закоммитьте и запушьте:

git add docs .github/workflows/pages.yml
git commit -m "Add project landing page and GitHub Pages workflow"
git push

3. Settings → Pages → Source: GitHub Actions

4. Сайт: https://trytonottry.github.io/CheckRKNTools/

После публикации в docs/index.html замените assets/og-image.jpg на полный URL:
https://trytonottry.github.io/CheckRKNTools/assets/og-image.jpg

## Вариант B: Deploy from a branch /docs

1. Положите сайт в docs/ на ветке master/main.
2. Settings → Pages → Deploy from a branch → folder /docs

## Локально

cd checkrkntools-site
python3 -m http.server 8080
