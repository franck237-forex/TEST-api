# To-Do App

Application de gestion de tâches avec authentification par email OTP.

## Stack
- **Backend** : Node.js / Express / MongoDB (MongoDB Atlas)
- **Frontend** : React (Create React App)
- **Email** : Nodemailer (SMTP Gmail)
- **Déploiement** : Render (backend) + Vercel (frontend)

## Fonctionnalités
- Inscription avec email OTP
- Connexion JWT
- Gestion des tâches (To-Do)
- Mot de passe oublié
- Supprimer mon compte
- Interface 100% responsive
- Admin dashboard

## Déploiement
### Backend (Render)
- Fichier : `render.yaml` (Blueprint)
- Root : `backend`
- Port : 5000

### Frontend (Vercel)
- Root : `frontend`
- Variable : `REACT_APP_API_URL` = URL backend + `/api`
