# Implémentation des menus et évènements

## Menus
### Première idée
Dans un premier temps, l'utilisateur utilise le menu pour importer ou créer une maladie, et ensuite modifier les paramètres s'il  le souhaite. En fait dans la partie création d'une maladie, on importe un modèle par défaut qui correspond à la modélisation que l'utilisateur choisit. Puis on lui laisse modifier la maladie.

### Deuxième idée
Comme on doit implémenter des évènements qui se déroulent pendant la simulation, et que ces évènements peuvent être des modifications des paramètres de la maladie (taux de contamination, ...) et également les status des frontières et les populations des pays, etc ; on se rend compte que l'initalisation d'une maladie par l'utilisateur à travers les menus sont égalements des changements, donc des évènements, qui sont particuliers puisqu'ils interviennent avant que la simulation n'ai réellement commencé : ces évènements s'appliquent à l'instant t=0, avant même que les équations de propagations et les flux de personnes entre les cellules soient prises en compte.

Pour cela on doit implémenter des menus (qui ne sont en fait que des `switch` pour appeler les bonnes méthodes) de façon à ce qu'il permettent le traitement des entrées utilisateur et des évènements.

## Évènements
We choose to represent events by a name, a timestamp and parameters which are stored in a hashtable and allow us to call getters and setters with those parameters. The name is a representation of the menu entries to follow (ex : 1;2;France;2;10000) to retrieve the right function (setters mainly) and then call them on the instance of model we have (the question of the abstract proprety of GenericModel is still in suspend).

Events are stored in a [PriorityQueue](https://docs.oracle.com/javase/8/docs/api/java/util/PriorityQueue.html) and of course the priority is the time of execution, the comparator is the natural comparator on double (as we use time a discrete time representation)

But after reflexion as we are storing events in a csv file format, and the entries of the csv won't have the same length as we have differents menus entries, requireing different number of parameters, we decided to switch to queue as the storage implies an order, and it becomes more easy for us to parse and use them, the disadvantage is that we are very dependent of our menus. If a menu changes, then our stored events become invalid. The type of stored elements is naturally String in the csv file so does the queue.
