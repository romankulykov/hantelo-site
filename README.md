# Hantelo website

Public static website for Hantelo, generated from the app's legal text resources with `site/build.py`.

The site contains the landing page, Privacy Policy, Terms of Use, and support information in English, Russian, German, Spanish, Portuguese, Latvian, Lithuanian, and Estonian. Google Play uses `/privacy/`.

To update the published pages, run `python3 site/build.py --release` in the app project and replace this repository's files with `site/dist/`.
