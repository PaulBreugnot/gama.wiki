[//]: # (keyword|concept_bdi)
# Using BEN (simple_bdi)
(Page under construction)

## Introduction to BEN

BEN (Behavior with Emotions and Norms) is an agent architecture providing social agents with cognition, emotions, emotional contagion, personnality, social relations and norms. This work has been done during he phd of Mathieu Bourgais, funded by the ANR ACTEUR.

The BEN architecture is accessible in GAMA through the use of the simple_bdi architecture when defining agents. This page indicates the theoretical running of BEN as well as the practicl way it has been implemented in GAMA.

This page features all the descriptions for the running of the BEN architecture. This page is updated with the version of BEN implemented in GAMA. To get more details on its implementation in GAMA, see operators related to BDI, BDI tutorials or GAML References/build-in architecture/BDI.

## The BEN architecture

![architectureBEN](https://github.com/mathieuBourgais/ExampleModels/blob/master/BEN%202019%20Angl.png)

Image principale, diagramme d'activité puis explication des prédicats + bases de donnée + perso, puis explication de chaque process dans chaque module (en reprenant thèse et article JAIR). Préciser les modifications entre l'implémentation et la théorie, donner des indications sur le codes quand cela est nécéssaire.

![activityDiagram](https://github.com/mathieuBourgais/ExampleModels/blob/master/activity%202019.png)

## Predicates, knowledge and personality

For example, the obedience used in the normative processes is computed as follows : 

obedience = ((C+A)/2)<sup>1/2</sup>

## Perception

## Managing knowledges
### Emotional engine

**Joy<sub>i</sub>(P<sub>j</sub>,j)** = Belief<sub>i</sub>(P<sub>j</sub>) \& Desire<sub>i</sub>(P)

**Sadness<sub>i</sub>(P<sub>j</sub>,j)** = Belief<sub>i</sub>(P<sub>j</sub>) \& Desire<sub>i</sub>(not P)

I[Em<sub>i</sub>(P)] = V[Belief<sub>i</sub>(P)] * V[Desire<sub>i</sub>(P)] * (1+(0,5-N))

### Social Engine

L[R<sub>i,j</sub>]=L[R<sub>i,j</sub>]+|L[R<sub>i,j</sub>]|(1-|L[R<sub>i,j</sub>]|)S[R<sub>i,j</sub>] +a<sub>L</sub> (1-|L[R<sub>i,j</sub>]|)(mPos-mNeg)

D[R<sub>i,j</sub>]=D[R<sub>i,j</sub>]+ a<sub>D</sub> (1-|D[R<sub>i,j</sub>]|)(mSE-mOE)

S[R<sub>i,j</sub>]=S[R<sub>i,j</sub>]+ S[R<sub>i,j</sub>] * (1-S[R<sub>i,j</sub>]) * (a<sub>S1</sub> (sim-opp)/(NbKnow) -a<sub>S2</sub> mNeg))

F[R<sub>i,j</sub>]=F[R<sub>i,j</sub>] * (1+L[R<sub>i,j</sub>])

## Making Decision

![cognitive engine](https://github.com/mathieuBourgais/ExampleModels/blob/master/cognitive%20engine.png)

## Dynamic knowledges
