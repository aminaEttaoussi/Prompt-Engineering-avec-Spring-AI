# 🩺 Application de Gestion des Consultations

## 📖 Description
Cette application JavaFX permet de gérer les consultations médicales (ajout, modification, suppression et recherche des consultations) avec une interface graphique intuitive et une base de données MySQL.

## 🚀 Fonctionnalités
- Ajouter une nouvelle consultation.
- Modifier une consultation existante.
- Supprimer une consultation.
- Rechercher par CIN, nom ou prénom.
- Rafraîchir la liste des consultations.

## 🛠️ Technologies utilisées
- **Java 21**
- **JavaFX**
- **MySQL**
- **Maven**
- **JDBC**

## 📷 Captures d’écran

### 🆕 Ajouter une consultation
![Ajouter Consultation](Ajouter%20.jpg)

### ✏️ Modifier une consultation
![Modifier Consultation](modifier.jpg)

### ❌ Supprimer une consultation
![Supprimer Consultation](SUPPRIMER.jpg)

### 📋 Liste des consultations
![Liste Consultations](Consultation.jpg)

## ⚙️ Installation et exécution

1. **Cloner le projet**
   ```bash
   git clone https://github.com/votre-utilisateur/gestion-consultations.git
   ```

2. **Importer dans IntelliJ IDEA ou Eclipse**  
   Assurez-vous que JavaFX est configuré.

3. **Configurer la base de données MySQL**
   ```sql
   CREATE DATABASE clinic_db;
   USE clinic_db;

   CREATE TABLE consultations (
       id INT AUTO_INCREMENT PRIMARY KEY,
       cin VARCHAR(50),
       nom VARCHAR(100),
       prenom VARCHAR(100),
       tel VARCHAR(20),
       date_consultation DATE,
       motif VARCHAR(255)
   );
   ```

4. **Mettre à jour les paramètres de connexion dans `Db.java`**
   ```java
   String url = "jdbc:mysql://localhost:3306/clinic_db?serverTimezone=UTC";
   String user = "root";
   String password = "";
   ```

5. **Lancer l'application**
   ```bash
   mvn clean javafx:run
   ```

---

📌 Développé par **Amina Ettaoussi**
