# E_Bank_front_back_end

## Description
E-Bank est une application bancaire complète développée avec **Spring Boot, Angular, Spring Security et JWT**.  
Elle permet de **consulter les clients, les comptes courants et épargne**, ainsi que les **opérations financières** (débit, crédit, virements) de manière sécurisée et centralisée.  
Le projet combine un **backend robuste** pour gérer les données et la sécurité, et un **frontend moderne et intuitif** pour offrir une expérience utilisateur fluide et agréable.  

Cette application est conçue pour répondre aux besoins d’une gestion bancaire sécurisée, avec un contrôle d’accès basé sur les rôles, garantissant que seules les personnes autorisées peuvent accéder aux informations sensibles.

---

## Fonctionnalités

### Front-end
- Interface utilisateur **Angular** pour visualiser les clients, comptes et opérations  
- Affichage clair et organisé des informations bancaires  
- Interface réactive et conviviale pour une navigation facile
  <img width="942" height="446" alt="login" src="https://github.com/user-attachments/assets/2823bc1d-ab35-4395-a478-f49289020edb" />


### Backend
- API REST **Spring Boot** sécurisée et performante  
- Gestion des entités bancaires : `Customer`, `BankAccount`, `CurrentAccount`, `SavingAccount`, `AccountOperation`  
- Couche DAO avec **Spring Data JPA** pour interagir avec la base de données H2  
- Couche Service et DTOs pour gérer la logique métier et transférer les données
  <img width="773" height="102" alt="database" src="https://github.com/user-attachments/assets/36032f4f-9c2d-46ca-a1ac-60283ba1b203" />


 


### Sécurité
- Authentification et contrôle d’accès avec **Spring Security**  
- Utilisation de **JWT (JSON Web Token)** pour simplifier les requêtes sécurisées  
- Différenciation des rôles utilisateurs : administrateur / utilisateur standard  
- Protection des endpoints critiques et des informations sensibles  

### Documentation et tests
- **Swagger** pour documenter les API REST de manière interactive  
- Possibilité de consulter facilement tous les endpoints, leurs paramètres et leurs réponses  
 pour valider les fonctionnalités et automatiser les tests  

---

## Technologies utilisées
- **Backend** : Spring Boot, JPA/Hibernate, H2 Database  
- **Frontend** : Angular, HTML, CSS, Bootstrap  
- **Sécurité** : Spring Security + JWT  

---

## Installation et utilisation
1. Cloner le projet :  
```bash
git clone <repo-url>
