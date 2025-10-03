1️⃣ Créer la base de données et la collection
use contact

db.liste_contacts.insertMany([
  { nom: "Ben", prenom: "Moris", email: "ben@gmail.com", age: 26 },
  { nom: "Kefi", prenom: "Seif", email: "kefi@gmail.com", age: 15 },
  { nom: "Emilie", prenom: "brouge", email: "emilie.b@gmail.com", age: 40 },
  { nom: "Alex", prenom: "brun", age: 4 },
  { nom: "Denzel", prenom: "Washington", age: 3 }
])

2️⃣ Afficher toute la liste des contacts
db.liste_contacts.find().pretty()

3️⃣ Afficher une seule personne par son _id

👉 D’abord, prenez l’_id d’un document (68df85644af2ecea01f50c29)

db.liste_contacts.findOne({ _id: ObjectId("68df85644af2ecea01f50c29") })

4️⃣ Afficher tous les contacts âgés de plus de 18 ans
db.liste_contacts.find({ age: { $gt: 18 } })

5️⃣ Afficher tous les contacts avec âge >18 et nom contenant "ah"
db.liste_contacts.find({
  age: { $gt: 18 },
  nom: { $regex: "ah", $options: "i" }
})

6️⃣ Modifier le prénom du contact "Kefi Seif" en "Kefi Anis"
db.liste_contacts.updateOne(
  { nom: "Kefi", prenom: "Seif" },
  { $set: { prenom: "Anis" } }
)

7️⃣ Supprimer les contacts âgés de moins de 5 ans
db.liste_contacts.deleteMany({ age: { $lt: 5 } })

8️⃣ Réafficher la liste des contacts
db.liste_contacts.find().pretty()