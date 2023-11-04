## Navigeer in het Bouw Fase
- [Eleventy starten](https://github.com/EmonaSantiago/15.TheTechStack/wiki/Bouwen#eleventy-starten)
- [Aantekeningen](https://github.com/EmonaSantiago/15.TheTechStack/wiki/Bouwen#mijn-aantekeningen-van-het-bouwen)


### Eleventy starten
**- Project starten met de volgende commands**
1. mkdir eleventy-sample 
2. cd eleventy-sample

**- Eleventy installeren **

3. npm init -y
4. npm install @11ty/eleventy --save-dev

**- Run eleventy**

5. npx @11ty/eleventy

**- Een start maken met wat richtingen**

6. echo '<!doctype html><title>Page title</title><p>Hi</p>' > index.html
7. echo '# Page header' > README.md

**- Volgende stap is het alweer laten runnen van eleventy**

8. npx @11ty/eleventy

**- Bekijken van je eleventy werk**

9. npx @11ty/eleventy --serve

**_Uitkomst_**

npx @11ty/eleventy --serve

[11ty] Writing _site/index.html from ./index.html (liquid)

[11ty] Writing _site/README/index.html from ./README.md (liquid)

[11ty] Wrote 2 files in 0.04 seconds (v2.0.0)

[11ty] Watching…

[11ty] Server at http://localhost:8080/

**_^ Localhoast link_**

### Mijn aantekeningen van het bouwen 
<img width="468" alt="Schermafbeelding 2023-11-04 om 20 53 16" src="https://github.com/EmonaSantiago/15.TheTechStack/assets/90447045/9e3acdcd-e189-402f-a7dd-e92fccea0a3e">
<img width="382" alt="Schermafbeelding 2023-11-04 om 20 53 04" src="https://github.com/EmonaSantiago/15.TheTechStack/assets/90447045/5d98977b-b059-4c32-9cb4-7a901485d4d7">
<img width="272" alt="Schermafbeelding 2023-11-04 om 20 55 21" src="https://github.com/EmonaSantiago/15.TheTechStack/assets/90447045/614927d1-cfef-4a24-ab66-978f533defec">

### Code Markdown
**Hoe gaat Eleventy aan het werk?** Eleventy maakt automatisch html mapjes. Ik werk voor de content in het markdown mapje. Daarin kan je je content in markdown taal bewerken en dit wordt gelijk in de website bewerkt. Dit gaat erg gemakkelijk.

<img width="1055" alt="Schermafbeelding 2023-11-04 om 21 12 18" src="https://github.com/EmonaSantiago/15.TheTechStack/assets/90447045/c26a682a-96fe-4154-80bd-32a4123c4920">


### Styling van de markdown
**Markdown content** Voor de stlijing maak ik een css map aan en benoem ik de html elementen op. 

<img width="1440" alt="Schermafbeelding 2023-11-04 om 21 14 43" src="https://github.com/EmonaSantiago/15.TheTechStack/assets/90447045/f6f2d521-4ce7-4514-99a5-87662b54558d">

**Navigatie**

<img width="90" alt="Schermafbeelding 2023-11-04 om 21 16 19" src="https://github.com/EmonaSantiago/15.TheTechStack/assets/90447045/abea95c1-ba3d-4a34-978b-ac4134789de1">
<img width="184" alt="Schermafbeelding 2023-11-04 om 21 16 32" src="https://github.com/EmonaSantiago/15.TheTechStack/assets/90447045/cc24c911-3f01-405a-becb-a8458e4c2189">
<img width="280" alt="Schermafbeelding 2023-10-08 om 20 43 59" src="https://github.com/EmonaSantiago/15.TheTechStack/assets/90447045/60222cf0-a2ce-4ddf-9ec4-4638122a9806">
