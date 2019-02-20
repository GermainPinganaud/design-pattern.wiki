# Design-pattern

## Exercice : Jeu de rôle (modélisation UML diagramme de classe)

1. Tous les personnes ont un nom et un niveau
- Deux grandes catégories : magiciens et cogneurs
- Les magicien ont besoin de « mana », ils disposent d’une certaine quantité et d’une capacité maximale
- Les cogneurs sont soit des guerriers soit des rôdeurs.
- Les guerriers doivent accumuler de la rage
- Les rôdeurs sont toujours accompagnés d’un familier qui possède son propre nom et son propre niveau. ils sont liés à la vie à la mort, si l’un meurt l’autre aussi.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/LQ3qHZj/schema.jpg" alt="schema" border="0"></a>

https://drive.google.com/open?id=1SUv_3G1ZOmt5WrihzzoMPaLQxkVWBe88

## Exercice : Decorator pattern

Soit la classe Email, avec un constructeur prenant le paramètre "texte" de type String 
et la méthode envoyer() qui écrit dans la console le contenu de l'email
On souhaite ajouter les fonctionnalités suivantes : 

envoyer un texte avec signature ajoutée automatiquement
envoyer un texte avec un "Bonjour madame, monsieur" ajouté automatiquement
envoyer un texte avec une signature et un "Bonjour madame, monsieur" ajoutés automatiquement
Proposer une solution utilisant le Decorator Pattern : UML + code JAVA (ou pseudo code) + code pour produire l'envoi des 3 messages cités

#### UML

<a href="https://imgbb.com/"><img src="https://i.ibb.co/f8mPGMH/DSC-0001.jpg" alt="DSC-0001" border="0"></a>

https://drive.google.com/file/d/1TKPpUzSGlrT1WpYxE2gRtSN1EM_Tq7jU/view?usp=sharing

#### Code



#### Code pour l'envoi des trois messages cités