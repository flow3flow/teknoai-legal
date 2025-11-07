# ⚖️ TeknoAI Legal - Assistant Juridique RAG

> **Assistant Intelligent en Droit Environnemental Belge et Wallon**  
> RAG (Retrieval-Augmented Generation) pour la consultation juridique environnementale

![TeknoAI Legal Interface](./assets/dashboard-dark.png)

---

## 🎯 Vue d'Ensemble

**TeknoAI Legal** est un assistant juridique intelligent spécialisé en droit environnemental belge et wallon. Le système utilise l'architecture RAG (Retrieval-Augmented Generation) pour fournir des réponses juridiques précises et sourcées à partir d'une base de connaissances documentaire.

### ✨ Fonctionnalités Clés
- 🔍 **Recherche sémantique** dans la législation environnementale
- 📚 **Base de connaissances** : textes légaux belges et wallons
- ⚡ **Réponses temps réel** avec citations de sources
- 🎨 **Interface moderne** (Dark/Light mode)
- 🔒 **Vérification juridique** des réponses générées par IA

**🌐 Application déployée** : [rag-one-gamma.vercel.app](https://rag-one-gamma.vercel.app)

---

## 📸 Interface

### Mode Sombre
![Interface Dark Mode](./assets/dashboard-dark.png)
*Interface principale avec chat conversationnel et assistant juridique*

### Mode Clair
![Interface Light Mode](./assets/dashboard-light.png)
*Mode clair pour une meilleure lisibilité en journée*

---

## 🏗️ Architecture RAG

```
┌─────────────────────────────────────────────────────────────────┐
│                    TEKNOAI LEGAL - ARCHITECTURE                  │
└─────────────────────────────────────────────────────────────────┘

┌──────────────────────┐
│   📄 DOCUMENTS       │
│  Législation belge   │
│  + Codes wallons     │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   🔪 CHUNKING        │
│  Découpage en        │
│  sections logiques   │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   🧠 EMBEDDINGS      │
│  Vectorisation       │
│  (OpenAI/HuggingFace)│
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   💾 SUPABASE        │
│  Vector Database     │
│  (pgvector)          │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐         ┌──────────────────────┐
│   🔍 RECHERCHE       │         │   🤖 LLM             │
│  Similarité cosinus  │────────▶│  Génération réponse  │
│  Top-K résultats     │         │  avec contexte       │
└──────────────────────┘         └──────────┬───────────┘
                                            │
                                            ▼
                                 ┌──────────────────────┐
                                 │   💬 INTERFACE       │
                                 │  Next.js + Vercel    │
                                 └──────────────────────┘
```

### 🔄 Flux de Traitement

1. **📥 Ingestion** : Documents juridiques importés
2. **✂️ Chunking** : Découpage en sections de ~500 tokens
3. **🧮 Embedding** : Transformation en vecteurs (768 dimensions)
4. **💾 Storage** : Stockage dans Supabase (pgvector)
5. **❓ Question** : L'utilisateur pose une question juridique
6. **🔍 Retrieval** : Recherche des chunks les plus pertinents (similarité cosinus)
7. **🤖 Generation** : Le LLM génère une réponse basée sur les chunks récupérés
8. **✅ Validation** : Vérification juridique recommandée

---

## 🛠️ Stack Technique

### **Frontend**
```yaml
Framework: Next.js 14 (App Router)
UI/UX: Tailwind CSS + Shadcn/ui
Deployment: Vercel
Theme: Dark/Light mode support
```

### **Backend & RAG**
```yaml
Vector Database: Supabase (PostgreSQL + pgvector)
Embeddings: OpenAI text-embedding-3-small (ou alternative)
LLM: GPT-4 / GPT-3.5-turbo / Claude (à confirmer)
Chunking: LangChain / Custom implementation
Similarity Search: Cosine similarity (Top-K retrieval)
```

### **DevOps & Infrastructure**
```yaml
Hosting: Vercel (Frontend + Serverless Functions)
Database: Supabase Cloud
CI/CD: Vercel automatic deployments
Monitoring: Vercel Analytics
```

---

## 📊 Métriques du Système

| Métrique | Valeur | Description |
|----------|--------|-------------|
| **Documents indexés** | ~100+ | Textes légaux belges et wallons |
| **Chunks totaux** | ~5000+ | Sections de 500 tokens |
| **Dimensions vecteurs** | 768 ou 1536 | Selon le modèle d'embedding |
| **Top-K récupération** | 3-5 | Nombre de chunks pertinents |
| **Latence recherche** | <200ms | Temps de recherche vectorielle |
| **Latence génération** | 2-5s | Temps de génération LLM |

---

## 🚀 Installation & Démarrage

### **Prérequis**
```bash
Node.js >= 18.x
npm >= 9.x ou pnpm
Compte Supabase
Clé API OpenAI (ou alternative)
```

### **Installation Locale**
```bash
# Cloner le repo
git clone https://github.com/flow3flow/teknoai-legal.git
cd teknoai-legal

# Installer les dépendances
npm install
# ou
pnpm install

# Configurer les variables d'environnement
cp .env.example .env.local

# Variables requises dans .env.local :
# NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
# NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_key
# OPENAI_API_KEY=your_openai_key

# Lancer en développement
npm run dev

# Ouvrir http://localhost:3000
```

### **Déploiement sur Vercel**
```bash
# Connecter à Vercel
vercel

# Déployer en production
vercel --prod
```

---

## 📁 Structure du Projet

```
teknoai-legal/
├── app/
│   ├── page.tsx                 # Page principale
│   ├── api/
│   │   ├── chat/route.ts        # API endpoint chat
│   │   └── search/route.ts      # API recherche RAG
│   └── layout.tsx
├── components/
│   ├── ChatInterface.tsx        # Interface de chat
│   ├── MessageBubble.tsx        # Bulle de message
│   ├── SearchBar.tsx            # Barre de recherche
│   └── ThemeToggle.tsx          # Switch dark/light
├── lib/
│   ├── supabase.ts              # Client Supabase
│   ├── embeddings.ts            # Service embeddings
│   └── rag.ts                   # Logique RAG
├── public/
│   └── assets/
│       ├── dashboard-dark.png
│       └── dashboard-light.png
├── .env.example
├── next.config.js
└── README.md
```

---

## 🔑 Configuration Supabase

### **1. Créer la table des embeddings**
```sql
-- Activer l'extension pgvector
create extension if not exists vector;

-- Créer la table
create table legal_documents (
  id bigserial primary key,
  content text not null,
  metadata jsonb,
  embedding vector(768), -- ou 1536 selon le modèle
  created_at timestamp with time zone default now()
);

-- Créer un index pour la recherche vectorielle
create index on legal_documents 
using ivfflat (embedding vector_cosine_ops)
with (lists = 100);
```

### **2. Fonction de recherche**
```sql
create or replace function search_documents(
  query_embedding vector(768),
  match_threshold float,
  match_count int
)
returns table (
  id bigint,
  content text,
  metadata jsonb,
  similarity float
)
language plpgsql
as $$
begin
  return query
  select
    legal_documents.id,
    legal_documents.content,
    legal_documents.metadata,
    1 - (legal_documents.embedding <=> query_embedding) as similarity
  from legal_documents
  where 1 - (legal_documents.embedding <=> query_embedding) > match_threshold
  order by legal_documents.embedding <=> query_embedding
  limit match_count;
end;
$$;
```

---

## 📚 Cas d'Usage

### **Exemples de questions supportées**

#### ✅ Questions générales
- "Quelles sont les obligations d'une entreprise en matière de gestion des déchets ?"
- "Quelle est la réglementation wallonne sur les émissions de CO₂ ?"

#### ✅ Questions spécifiques
- "Quel est le délai pour déposer une demande de permis d'environnement ?"
- "Quelles sont les sanctions en cas de pollution des eaux ?"

#### ✅ Comparaisons
- "Quelle est la différence entre le droit belge et wallon sur la protection des sols ?"

#### ⚠️ Limitations
- Le système est limité aux documents indexés
- Les réponses doivent être vérifiées par un professionnel du droit
- Pas de conseil juridique personnalisé (usage informatif uniquement)

---

## 🔐 Disclaimer Juridique

> ⚠️ **Avertissement Important**
> 
> TeknoAI Legal est un outil d'assistance à la recherche juridique et ne constitue pas un conseil juridique professionnel. Les réponses générées par l'IA doivent toujours être vérifiées par un avocat ou un juriste qualifié. L'utilisation de cet outil ne crée aucune relation avocat-client.

---

## 🎯 Roadmap

### ✅ Phase 1 - MVP (Complétée)
- [x] Chunking des documents juridiques
- [x] Génération des embeddings
- [x] Création de la base vectorielle (Supabase)
- [x] Interface de chat basique
- [x] Recherche RAG fonctionnelle
- [x] Déploiement sur Vercel

### 🚧 Phase 2 - Améliorations (En cours)
- [ ] Ajout de filtres de recherche (date, juridiction, thème)
- [ ] Citations automatiques des sources légales
- [ ] Historique des conversations
- [ ] Export des réponses (PDF)
- [ ] Multi-langue (FR/NL)

### 🔮 Phase 3 - Avancée (Futur)
- [ ] Authentification utilisateur
- [ ] Sauvegarde des favoris
- [ ] Analyse de documents uploadés
- [ ] API publique pour intégrations
- [ ] Dashboard analytics pour admins

---

## 🤝 Contribution

Les contributions sont les bienvenues ! 

### **Comment contribuer ?**
1. Fork le projet
2. Créer une branche (`git checkout -b feature/AmazingFeature`)
3. Commit (`git commit -m 'Add AmazingFeature'`)
4. Push (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

---

## 📝 License

Ce projet est sous licence **MIT** - voir le fichier [LICENSE](LICENSE) pour plus de détails.

---

## 📞 Contact

**Développeur & DevOps Engineer**  
**Florence Jaymes**

- 📧 **Email** : florence.jaymes@gmail.com
- 🔗 **LinkedIn** : [florence-jaymes](https://www.linkedin.com/in/florence-jaymes)
- 🐙 **GitHub** : [@flow3flow](https://github.com/flow3flow)
- 🌐 **Demo Live** : [rag-one-gamma.vercel.app](https://rag-one-gamma.vercel.app)

---

## 🙏 Technologies Utilisées

Merci aux technologies open-source qui rendent ce projet possible :
- Next.js & Vercel
- Supabase & pgvector
- OpenAI API
- Tailwind CSS
- LangChain

---

<div align="center">

**⚖️ Développé avec passion pour la tech juridique et l'IA 🤖**

*"Rendre le droit environnemental accessible grâce à l'IA"*

[⬆ Retour en haut](#️-teknoai-legal---assistant-juridique-rag)

</div>