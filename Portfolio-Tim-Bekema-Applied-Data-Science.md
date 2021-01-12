# Inhoud

# DataCamp

# Research Project: OrthoEyes

## Task Definition

## Evalution

## Conclusions

## Planning

# Predictive analysis

## Selecting a Model
Uit het paper van Tony en Jeroen was een van de opmerkingen dat er te weinig was gekeken naar andere mogelijke State-of-the-Art ensemble methodes. Daaruit heeft de projectgroep gekozen om deze ensembles zelf te implementeren om dit vervolgens te vergelijken met het huidige OR-Ensemble. Ik nam de taak van het Random Forest op mij. Dit is een van de methodes die beschreven stond in de oude paper.

Het Random Forest model is een classifier die gebruikt maakt van verschillende beslisbomen. Deze beslisbomen zijn opgebouwd uit verschillende features. Het algoritme moet het verschil zien tussen de controle groep en de patiënten groep. Random Forest kan op een verklaarbare manier laten zien hoe het aan haar voorspelling komt. 

De beslisbomen die uit het Random Forest komen zijn niet allemaal hetzelfde. Alle uitslagen van het Random Forest worden omgezet naar één definitieve uitslag. Dit maakt het model betrouwbaarder dan een enkele beslisboom. 

https://builtin.com/data-science/random-forest-algorithm#how

## Configuring a model
Het Random Forest ensemble heeft veel verschillende hyperparameters. Deze kunnen allemaal geoptimaliseerd worden. Om dit handmatig te doen duurt vrij lang. Gelukkig heeft SkLearn een ingebouwde methode om op de meest optimale hyperparameters te komen. Hiervoor heb ik gebruik gemaakt van RandomizedSearchCV uit sklearn.model_selection. Ik heb vervolgens alle hyperparameters opgeschreven (**LINKEN NAAR AFBEELDING**). RandomizedSearchCV zoekt vervolgens naar de combinatie die de meest optimale resultaten teruggeeft. Deze heb ik vervolgens toegepast op het daadwerkelijke model. (**Model hyperparameters laten zien**)

## Training the Model
Het model is getraind met StratifiedKfold. Dit is een vorm van Cross-Validation. Dit zorgt ervoor dat er verschillende 'folds' bestaan. Elke 'fold' heeft ongeveer dezelfde hoeveelheid aantallen in de verschillende categorieën. De categorieën waar meer gegevens in zitten worden hierdoor gebalanceerd.
Op elke fold wordt het model getraind en gevalideerd. Om zeker te zijn dat er geen onbetrouwbare resultaten uitkomen. 

## Evaluating the model
Om het model goed te kunnen controleren wordt er getoetst op 'Precision', 'Recall', en 'Accuracy'. Waarbij 'Precision' belangrijk is voor het domeinprobleem. Met een precisie van 1.0 worden namelijk alleen personen die ook echt patiënt zijn geclassificeerd als patiënt. Deze evaluatie is gemaakt op de aparte test set. Deze is nog nooit gezien door het model. Deze resultaten worden vergeleken met de resultaten van andere projectgenoten. 

**Afbeelding evaluatie 1234**

**Afbeelding evaluatie 234**

Met behulp van het Random Forest is ook duidelijk te maken welke features het zwaarst meewegen. Dit hebben we kunnen gebruiken voor verder onderzoek naar de features. Het was opvallend om te zien dat de top 10 bijna identiek was aan die van de andere modellen. Oftewel, dat zijn de belangrijkste features. 

## Visualizing the outcome of a mode
Om duidelijk te maken hoe zo een beslisboom uit het Random Forest eruit ziet heb ik een willekeurige boom genomen. De features die gebruikt worden en de stappen die het model maakt zijn makkelijk te volgen. Dit is ook uit te leggen aan mogelijke eindgebruikers. Daardoor is deze methode geen black box. Wat een van de voorwaarde is van de opdrachtgever. 
**AFBEELDING BOOM**  

# Domain knowledge

## Introduction of the subject field

## Literature research

## Explanation of Terminology, jargon and definitions

# Data preprocessing

## Data exploration

## Data cleansing

## Data preparation

## Data explanation

## Data visualization (exploratory)




# Communication

## Presentations 

## Writing paper



# Reflection