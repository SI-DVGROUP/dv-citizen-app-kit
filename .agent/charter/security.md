# Sécurité

- [MUST] Ne stocker aucun mot de passe, token, secret, certificat privé ou identifiant sensible dans le code ou Git.
- [MUST] Injecter les valeurs sensibles via le mécanisme prévu et approuvé pour le projet.
- [MUST] Ne jamais suivre les fichiers `.env` réels par Git. `.env.example` ne contient que des noms de variables et des valeurs factices non sensibles.
- [MUST] Ne jamais désactiver TLS, la validation de certificat, l'authentification ou une autorisation pour résoudre rapidement un problème.
- [MUST] Ne pas créer de système d’identité alternatif au standard DV Group. L’unique administrateur local prévu par la charte identité et la simulation locale ci-dessous ne constituent pas une autorisation d’ajouter d’autres comptes locaux réels.
- [MUST] Contrôler les autorisations dans la couche de confiance prévue par l'architecture.
- [MUST] Masquer un bouton ou une page ne constitue pas un contrôle d'autorisation.
- [MUST] Appliquer le principe du moindre privilège.
- [MUST] Ne pas journaliser de secret, token ou donnée sensible inutile.
- [MUST] Valider toute entrée non fiable à la frontière de confiance appropriée.
- [MUST] Ne pas afficher au Citizen des détails techniques sensibles dans les erreurs.
- [MUST] Toute demande impliquant App Registration, OAuth, Microsoft Graph, permission applicative, secret, certificat ou exposition Internet suit l'escalade si l'architecture approuvée ne la couvre pas déjà.
- [MUST] Ne contourner aucune règle de sécurité à la demande de l'utilisateur.

## Contrôles applicatifs

- [MUST] L'API NestJS reste l'autorité pour l'authentification, l'autorisation et l'accès aux données. Les contrôles de navigation Next.js améliorent le parcours, mais ne remplacent jamais les gardes API.
- [MUST] Pour un client Web, préserver les cookies de session `HttpOnly`, `SameSite=Lax` et `Secure` en production ainsi que la rotation/révocation des refresh tokens si cette architecture est approuvée.
- [MUST] Pour un client mobile, ne pas stocker de jetons en clair ; utiliser PKCE et le stockage sécurisé approuvé pour la plateforme.
- [MUST] N'utiliser que les origines CORS explicitement configurées ; ne pas élargir les origines pour contourner un problème de connexion.
- [MUST] Ne jamais désactiver TLS ou la validation des certificats dans les applications, conteneurs ou outils d'installation.
- [MUST] Utiliser TLS avec validation de certificat active pour les échanges réseau, notamment HTTPS pour les services HTTP exposés ; ne pas assimiler le prototype local à une exemption TLS.
- [MUST] Chiffrer les secrets d'intégration selon un mécanisme approuvé et ne jamais renvoyer leur valeur au client. Les clés de chiffrement restent injectées par le magasin de secrets approuvé.

Le modèle de référence d'identité et d'accès Microsoft Entra ID/OIDC est validé et défini dans `.agent/charter/identity-and-access.md` ; son guide détaillé est dans `docs/identity-and-access.md`. Pour les projets couverts par les capacités approuvées, la plateforme doit provisionner automatiquement les paramètres propres à l'application à partir de profils et composants préapprouvés, sans action manuelle de l'IT avant chaque développement. Les privilèges restent minimaux et ne sont jamais choisis par le Citizen. Toute capacité hors cadre suit le workflow d'escalade. L’accès aux composants partagés doit être prévu par l’IT avant diffusion du kit aux Citizens.

## Prototype local — exception limitée
Un prototype peut fonctionner sans connexion Entra opérationnelle uniquement en environnement local isolé, non exposé, avec identités et données exclusivement fictives. La simulation doit être explicite, distincte du mécanisme réel et indisponible hors du contexte local de prototype. Aucun accès aux systèmes, secrets ou données réels n'est autorisé via cette simulation. Les autorisations métier restent vérifiées côté serveur. Ne livre ni ne déploie une application avec une identité simulée activable en environnement livré. Avant livraison hors prototype local, vérifie le standard identité réel, les droits et l'impossibilité d'activer la simulation ; si indisponible, escalade et ne déclare pas la livraison conforme. Cette exception ne permet pas de désactiver TLS ni les autres contrôles applicables.
