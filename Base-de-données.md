# Conception BDD

## Users
* id
* firstname
* lastname
* email
* password
* birthDate
* inscriptionDate
* rememberToken
* admin

## Classes
* id
* name
* school
* scholarDate
* createur -> users.id
* school -> school.id
* admin -> users.id

## Lessons
* id
* name
* date
* createur -> users.id
* idClass -> classes.id
* admin -> users.id

## Notes
* id
* path ???
* creationDate
* owner -> users.id

## Shcool
* id
* name
* location -> location.id

## Files
* id
* path
* classes -> classes.id

## Location
* id
* npa
* city
* country
* adresse


