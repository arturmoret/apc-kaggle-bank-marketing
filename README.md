# Cas Kaggle: Bank Marketing

Artur Moret González, NIU 1641036. Aprenentatge Computacional, UAB, curs 2026-27.

Predicció de la contractació de dipòsits a termini en les campanyes de màrqueting telefònic d'un banc portuguès. Tot el treball és al notebook cas_kaggle_bank_marketing.ipynb, i aquest README en resumeix els resultats. Les figures i les taules del README són un resum de les del notebook i tenen numeració pròpia.

## Dades

- **Dataset:** Bank Marketing, fitxer bank-additional-full.csv, amb 41.188 clients i 21 columnes.
- **Font:** https://www.kaggle.com/datasets/henriqueyamahata/bank-marketing, que és una còpia de les dades del repositori UCI.
- **Article original:** S. Moro, P. Cortez i P. Rita. A Data-Driven Approach to Predict the Success of Bank Telemarketing. Decision Support Systems, volum 62, pàgines 22 a 31, 2014.
- **Llicència de les dades:** CC BY 4.0, la del repositori UCI.

## Estructura del repositori

- **cas_kaggle_bank_marketing.ipynb:** el notebook amb tot el treball, executat i amb les sortides.
- **data/:** el fitxer de dades i bank-additional-names.txt, la documentació de les variables.
- **figures/:** les figures que genera el notebook.
- **resultats_cerca.json:** els resultats de la cerca d'hiperparàmetres. Si existeix, el notebook els llegeix en lloc de repetir la cerca, que tarda força. Per tornar-la a fer, només cal esborrar-lo.
- **requirements.txt:** les llibreries i les versions que he fet servir.

## Com executar-lo

```
pip install -r requirements.txt
```

Després, obre cas_kaggle_bank_marketing.ipynb amb Jupyter o amb VS Code i executa totes les cel·les. He fet servir Python 3.14.

La partició aleatòria, la validació creuada i el Random Forest fan servir la llavor 13, així que els resultats surten iguals a cada execució.

## 1. Introducció a la base de dades

Cada fila és un client contactat durant una campanya del banc, entre maig de 2008 i novembre de 2010. Hi ha 20 atributs en quatre blocs, que són les dades del client, el darrer contacte, la campanya i el context econòmic. La variable objectiu y diu si el client contracta un dipòsit a termini.

Només l'11,3 % dels clients contracten. Un model que digués sempre que no encertaria el 88,7 % dels casos, i per això l'accuracy no serveix per triar el model.

![Distribució de y](figures/distribucio_y.png)

Figura 1. Distribució de la variable objectiu.

## 2. Anàlisi d'atributs

El percentatge de yes canvia molt amb el temps. Passa del 2,1 % a les primeres trucades al 52,1 % a les darreres, al mateix temps que l'euríbor cau per la crisi financera. Per això cal fer també una validació temporal, a més de l'aleatòria.

![Evolució temporal](figures/evolucio_temporal.png)

Figura 2. Percentatge de yes i euríbor a 3 mesos en 20 blocs de files consecutives, en ordre de data.

Els atributs que més es relacionen amb y són el resultat de la campanya anterior, les variables econòmiques, el tipus de contacte i la feina. Hi ha tres casos que necessiten un tractament especial:

- **duration:** la durada de la trucada té la correlació més alta amb y, 0,41, però només es coneix quan la trucada ja ha acabat. És data leakage i no pot entrar al model final.
- **pdays:** el 96,3 % dels valors són 999. Segons la documentació vol dir que el banc no havia contactat mai el client, però hi ha 4.110 clients amb 999 que sí que tenien contactes anteriors. El que porta informació és si se'n coneix el valor, i per això val més convertir-la en una variable de sí o no.
- **unknown:** a default és el 20,9 % de les files i aquests clients contracten menys de la meitat que els altres. Porta informació i val més deixar-lo com una categoria més.

![Variables categòriques](figures/categoriques.png)

Figura 3. Percentatge de yes per categoria. La línia discontínua és la mitjana global.

Tres de les variables econòmiques, emp.var.rate, euribor3m i nr.employed, estan molt correlacionades entre elles, amb correlacions d'entre 0,91 i 0,97.

![Correlacions](figures/correlacions.png)

Figura 4. Correlacions entre les variables numèriques i contracta, que val 1 si el client contracta.

## 3. Preprocessat i protocol de validació

Després de treure les 12 files duplicades queden 41.176 clients i 19 atributs. Les variables categòriques passen per un one-hot i les numèriques per una estandardització, dins d'un Pipeline perquè tot s'ajusti només amb les dades d'entrenament.

Taula 1. Protocol de validació.

| Peça | Decisió |
|---|---|
| Partició principal | Aleatòria i estratificada, 80 % de train i 20 % de test, amb un 11,3 % de yes a tots dos |
| Partició temporal | Dins del train, el 80 % de trucades més antigues per entrenar i el 20 % més recent com a validació, amb un 6,4 % i un 30,8 % de yes |
| Selecció | GridSearchCV amb StratifiedKFold de 5 particions dins del train |
| Mètrica principal | Average precision, perquè les classes estan desequilibrades |
| Baseline | Dir sempre que no, amb una average precision de 0,113 |
| Test | Una sola vegada, amb el model final i el llindar ja tancats |

## 4. Models i comparativa

Primer he comprovat què passa amb duration. Amb aquesta variable la regressió logística passa de 0,45 a 0,60 d'average precision, però és una millora que no es pot aprofitar, perquè la durada només es coneix després de la trucada.

Després he comparat quatre models sense duration, amb GridSearchCV i validació creuada de 5 folds.

Taula 2. Average precision i ROC-AUC en validació creuada, amb els millors hiperparàmetres de cada model i el temps de la cerca.

| Model | Millors hiperparàmetres | Average precision | ROC-AUC | Minuts de cerca |
|---|---|---|---|---|
| Random Forest | max_depth 16, min_samples_leaf 10 | 0,474 ± 0,016 | 0,799 | 4,1 |
| Regressió logística | C igual a 1 | 0,450 ± 0,018 | 0,789 | 0,2 |
| k-NN | n_neighbors igual a 101 | 0,437 ± 0,016 | 0,783 | 0,4 |
| SVM amb kernel RBF | C igual a 0,1 | 0,406 ± 0,011 | 0,703 | 31,7 |
| Baseline | Dir sempre que no | 0,113 | 0,500 | 0 |

![Comparativa de models](figures/comparativa_models.png)

Figura 5. Average precision de cada model en validació creuada, amb la desviació entre folds.

![Corbes de validació](figures/corbes_validacio.png)

Figura 6. Corbes ROC i precision-recall dels quatre models, amb les puntuacions de validació creuada.

**Model final: Random Forest.** Té l'average precision més alta i guanya la regressió logística als 5 folds de la validació creuada, per entre 0,014 i 0,032.

**Validació temporal:** si els models s'entrenen amb les trucades més antigues del train i es proven amb les més recents, la ROC-AUC baixa. La del Random Forest passa de 0,799 a 0,733, i la de la regressió logística, de 0,789 a 0,747, que hi queda una mica per sobre. Mantinc el Random Forest perquè la diferència és petita i és una sola partició, però la validació aleatòria és optimista per a un ús real.

## 5. Resultats

El llindar l'he triat amb les prediccions de validació del train, suposant que cada trucada costa 5 € i que cada contracte deixa 50 €. El llindar amb menys cost és 0,12. Després he avaluat el model final una sola vegada amb el test.

Al test, el Random Forest té una average precision de 0,469 i una ROC-AUC de 0,807.

Taula 3. Polítiques de trucades al test.

| Política | Clients trucats | Precisió | Recall | Cost per client |
|---|---|---|---|---|
| No trucar a ningú | 0 % | 0 | 0 | 5,07 € |
| Trucar a tothom | 100 % | 0,113 | 1 | 4,44 € |
| Model amb llindar 0,5 | 4,7 % | 0,628 | 0,260 | 3,84 € |
| Model amb llindar 0,12 | 18,7 % | 0,390 | 0,648 | 2,36 € |

Amb el llindar de 0,12, el banc truca a menys d'una cinquena part dels clients i troba prop de dos terços dels que contracten.

![Resultats al test](figures/resultats_test.png)

Figura 7. Corba ROC, corba precision-recall i matriu de confusió del model final al test.

L'auditoria per subgrups mostra que el model no tracta igual tots els grups. Troba el 96 % dels clients de 60 anys o més que contracten, però només el 55 % dels de 30 a 59 anys i el 26 % dels blue-collar.

![Subgrups per edat](figures/subgrups_edat.png)

Figura 8. Precisió i recall per grup d'edat al test, amb el llindar de 0,12.

Els atributs més importants del Random Forest són les variables econòmiques, que sumen gairebé la meitat de la importància, i després els relacionats amb la campanya anterior i l'edat.

![Importància dels atributs](figures/importancia_atributs.png)

Figura 9. Els 15 atributs més importants del Random Forest.

## 6. Conclusions

1. El context econòmic pesa molt. El percentatge de yes passa del 2 % al 52 % al llarg del període, al mateix temps que cau l'euríbor, i al model les variables econòmiques sumen gairebé la meitat de la importància.
2. duration és data leakage i l'he treta, encara que amb ella els resultats semblarien molt millors.
3. El millor model és el Random Forest, amb una average precision de 0,474 en validació i de 0,469 al test, davant del 0,113 de la baseline. Guanya la regressió logística als 5 folds.
4. El llindar triat pel cost redueix el cost per client de 4,44 € trucant a tothom a 2,36 €.
5. La validació temporal mostra que el model perd qualitat amb dades posteriors a l'entrenament, i que s'ha de tornar a entrenar si el context canvia.
6. El recall és molt més baix per als clients de 30 a 59 anys i per als blue-collar.

**Condició de no ús:** el model no s'ha de fer servir per descartar clients de manera automàtica, ni en un context econòmic diferent del de les dades sense tornar-lo a validar. La model card completa és a l'apartat 6.2 del notebook.

## Declaració d'ús d'IA

És a l'apartat 7 del notebook.
