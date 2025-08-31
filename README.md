# Architecture 100% Serverless AWS avec CI/CD

## **Introduction :**

Bienvenue dans le monde de l’informatique serverless, où les développeurs sont libérés de la gestion des serveurs. Le déploiement du code devient simple, avec un accent mis sur le déploiement des fonctions plutôt que sur la gestion des serveurs. Initialement synonyme de FaaS, la technologie serverless a débuté avec **AWS Lambda** d’**Amazon Web Services**. Elle s’est maintenant élargie pour couvrir divers services managés comme les bases de données et le stockage, dépassant son approche initiale centrée sur les fonctions.

Malgré son nom, *serverless* ne signifie pas « sans serveur ». Il s’agit plutôt d’un transfert de responsabilité — les développeurs n’ont plus besoin de gérer, provisionner ou voir les serveurs sous-jacents. Cela leur permet de se concentrer sur l’écriture d’un code efficace sans être distraits par les complexités liées aux serveurs.

Dans cet article, nous allons explorer un exemple pratique d’architecture entièrement serverless mise en œuvre avec **Terraform** — un outil IaC populaire — et un CI/CD réalisé avec **GitHub Actions**. 
J’ai une API Cloud Native en NodeJS que j’ai utilisée pour déployer dans cette architecture. Cette API est spécifiquement conçue pour utiliser les services serverless AWS.

**Architecture :**

![](https://miro.medium.com/v2/resize:fit:1146/1*NN5kTCl1ljuIJ-2dfT7bMQ.gif)

L’objectif de ce projet est de déployer l’API sur le cloud public AWS en utilisant uniquement des composants serverless.

Les services serverless utilisés dans ce projet :

- API Gateway
- Lambda
- Aurora Serverless (MySQL)
- AWS Simple Storage Service (S3)
- AWS Secrets Manager
- AWS Certificate Manager (ACM)
- Cloudwatch Logs et Metrics
- Route53

Secrets Manager stocke les identifiants de base de données en toute sécurité et les fait pivoter tous les 7 jours.  
Lambda est lancé dans le sous-réseau privé VPC. L’accès à Secrets Manager depuis le VPC se fait via un **VPC Interface Endpoint**, et l’accès à S3 via un **VPC Gateway Endpoint**.

## Terraform

Terraform est un outil open source d’Infrastructure as Code qui permet de créer, modifier et améliorer l’infrastructure de manière sûre et prévisible.

### Mise en place de l’infrastructure avec Terraform

```bash
terraform init
terraform plan
terraform apply
terraform destroy
```

## **Services clés et fonctionnalités :**

1. **AWS Lambda :** Fonction serverless qui exécute le code sans gestion de serveur, avec scalabilité automatique et intégration CloudWatch.  
2. **Aurora Serverless :** Base de données cloud optimisée, supporte PostgreSQL et MySQL avec haute disponibilité et performance.  
3. **Amazon S3 :** Service de stockage objet durable et hautement disponible. Ici utilisé pour stocker des images binaires de l’API.  
4. **API Gateway :** Permet d’exposer facilement des API (REST, HTTP, WebSocket), gérer les versions, l’authentification, la validation et la mise en cache.  

### Services gérés supplémentaires :

- **AWS CloudWatch** pour logs et métriques.  
- **VPC** pour l’isolation réseau.  
- **Amazon Route53** pour la gestion DNS avec SLA 100%.  

# **Considérations de sécurité :**

1. **ACM (AWS Certificate Manager)** pour la gestion des certificats TLS/SSL.  
2. **AWS Secrets Manager** pour le stockage et la rotation automatique des secrets.  
3. **Groupes de sécurité** pour restreindre l’accès aux ressources.  
4. **VPC Endpoints** pour accéder aux services AWS via un réseau privé.  
5. **IAM Roles** pour accorder les permissions nécessaires aux Lambdas et autres services.  

# **CI/CD :**

La pipeline CI/CD repose sur :

![](https://miro.medium.com/v2/resize:fit:802/1*xo6Jp9JX8JBOMi5YIGkm_Q.jpeg)

1. **Git** pour la gestion de version.  
2. **GitHub Actions** pour automatiser build, tests et déploiement via AWS CLI.  

Un **utilisateur IAM dédié** est créé pour GitHub Actions, avec clés et secrets stockés dans GitHub Secrets.

# **Serverless API**

API Cloud Native conçue pour s’exécuter sur AWS avec Lambda, API Gateway, Secrets Manager, etc.

### Prérequis pour exécution locale :

```bash
npm install
npm start
npm test
```

### Endpoints Utilisateurs :

```http
GET /healthz
GET /v1/user/{userId}
POST /v1/user
PUT /v1/user/{userId}
```

### Endpoints Produits :

```http
GET /v1/product/{productId}
POST /v1/product
PUT /v1/product/{productId}
PATCH /v1/product/{productId}
DELETE /v1/product/{productId}
```
