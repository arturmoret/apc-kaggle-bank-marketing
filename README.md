# Cas Kaggle: Bank Marketing

Artur Moret González, NIU 1641036. Aprenentatge Computacional, UAB, curs 2026-27.

Predicció de la contractació de dipòsits a termini en les campanyes de màrqueting telefònic d'un banc portuguès. Tot el treball és al notebook cas_kaggle_bank_marketing.ipynb, i aquest README en resumeix els resultats. Les figures del README són un resum de les del notebook i tenen numeració pròpia.

## Dades

- **Dataset:** Bank Marketing, fitxer bank-additional-full.csv, amb 41.188 clients i 21 columnes.
- **Font:** https://www.kaggle.com/datasets/henriqueyamahata/bank-marketing, que és una còpia de les dades del repositori UCI.
- **Article original:** S. Moro, P. Cortez i P. Rita. A Data-Driven Approach to Predict the Success of Bank Telemarketing. Decision Support Systems, volum 62, pàgines 22 a 31, 2014.
- **Llicència de les dades:** CC BY 4.0, la del repositori UCI.

## Estructura del repositori

- **cas_kaggle_bank_marketing.ipynb:** el notebook amb tot el treball, executat i amb les sortides.
- **data/:** el fitxer de dades i bank-additional-names.txt, la documentació de les variables.
- **figures/:** les figures que genera el notebook.
- **requirements.txt:** les llibreries i les versions que he fet servir.

## Com executar-lo

```
pip install -r requirements.txt
```

Després, obre cas_kaggle_bank_marketing.ipynb amb Jupyter o amb VS Code i executa totes les cel·les. He fet servir Python 3.14.

## Estat del treball

Apartats fets:

1. Introducció a la base de dades

Apartats pendents:

2. Anàlisi d'atributs
3. Preprocessat i protocol de validació
4. Models i comparativa
5. Resultats
6. Conclusions i model card
7. Declaració d'ús d'IA

## 1. Introducció a la base de dades

Cada fila és un client contactat durant una campanya del banc, entre maig de 2008 i novembre de 2010. Hi ha 20 atributs en quatre blocs, que són les dades del client, el darrer contacte, la campanya i el context econòmic. La variable objectiu y diu si el client contracta un dipòsit a termini.

Només l'11,3 % dels clients contracten. Un model que digués sempre que no encertaria el 88,7 % dels casos, i per això l'accuracy no serveix per triar el model.

![Distribució de y](figures/distribucio_y.png)

Figura 1. Distribució de la variable objectiu.
