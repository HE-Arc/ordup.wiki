# Modèle Conceptuel de données

![](https://i.imgur.com/ZOUeT3q.png)

# Modèle Logique de données

![](https://i.imgur.com/su1hlsd.png)

# Table des contraintes (à voir)

## Employee

| champ | type | longueur | null | défaut |
|---|---|---|---|---|
| id | INT | - | non  | - |
| firstname | STRING | 30 | non | - |
| lastname | STRING | 30 | non | - |
| email | STRING | 30 | non | - |
| telephone | STRING | 10 | oui | - |
| password | STRING | 255 | non | - |
| isBarman | BOOLEAN | 1 | non | false |

| clé | champ(s) | cible |
|---|---|---|
| Primary key | id | - |
| Unique key | email | - |

## Command

| champ | type | longueur | null | défaut |
|---|---|---|---|---|
| id | INT | - | non  | - |
| barman_id | INT | - | non | - |
| waiter_id | INT | - | non | - |
| place_id | INT | - | non | - |
| amount | FLOAT | - | oui | 0 |
| isPaid | BOOLEAN | 1 | non | false |
| hour | DATETIME | - | non | date.now() |

| clé | champ(s) | cible |
|---|---|---|
| Primary key | id | - |
| Foreign key | barman_id | Employee.id |
| Foreign key | waiter_id | Employee.id |
| Foreign key | place_id | Place.id |

## Category

| champ | type | longueur | null | défaut |
|---|---|---|---|---|
| id | INT | - | non  | - |
| name | STRING | 20 | non | - |
| required age | INT | - | oui | 0 |

| clé | champ(s) | cible |
|---|---|---|
| Primary key | id | - |

## Drink

| champ | type | longueur | null | défaut |
|---|---|---|---|---|
| id | INT | - | non  | - |
| type_id | INT | - | oui | - |
| name | STRING | 20 | non | - |
| price | FLOAT | - | oui | 0.0 |

| clé | champ(s) | cible |
|---|---|---|
| Primary key | id | - |
| Foreign key | type_id | Type.id |

## Drink_in_Command

| champ | type | longueur | null | défaut |
|---|---|---|---|---|
| id | INT | - | non  | - |
| drink_id | INT | - | non | - |
| command_id | INT | - | non | - |
| quantity | INT| - | non | - |

| clé | champ(s) | cible |
|---|---|---|
| Primary key | id | - |
| Foreign key | drink_id | Drink.id |
| Foreign key | command_id | Command.id |

## Bar_Table

| champ | type | longueur | null | défaut |
|---|---|---|---|---|
| id | INT | - | non  | - |
| name | STRING | 20 | non | - |

| clé | champ(s) | cible |
|---|---|---|
| Primary key | id | - |
| Unique key | name | - |