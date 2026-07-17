# 🔗 Lab 6 — Verifying Cisco HDLC Encapsulation

![Cisco](https://img.shields.io/badge/Cisco-CCNA-blue?style=for-the-badge&logo=cisco&logoColor=white)
![PacketTracer](https://img.shields.io/badge/Packet%20Tracer-8.x-orange?style=for-the-badge&logo=cisco)
![Status](https://img.shields.io/badge/Status-✅%20Completed-brightgreen?style=for-the-badge)
![Lab](https://img.shields.io/badge/101%20Labs-Lab%206-purple?style=for-the-badge)
![HDLC](https://img.shields.io/badge/HDLC-Default%20Encapsulation-red?style=for-the-badge)

---

## 📋 Description

Sixième lab du livre **101 Labs Cisco CCNA (200-301)**.
L'objectif est de vérifier l'encapsulation **HDLC** qui est
l'encapsulation par défaut sur toutes les interfaces Serial
des routeurs Cisco IOS.

### Objectifs
- ✅ Configurer les **hostnames** sur R1 et R2
- ✅ Activer les interfaces **Serial Se0/0/0**
- ✅ Configurer le **clock rate 256 Kbps** sur R2
- ✅ Vérifier l'encapsulation **HDLC** par défaut
- ✅ Activer le **debug** pour voir les keepalives HDLC
- ✅ Tester la **connectivité** entre R1 et R2

---

## 📖 Théorie HDLC

### C'est quoi HDLC ?
```
→ High-Level Data Link Control
→ Protocole couche 2 (liaison de données)
→ Encapsulation PAR DÉFAUT sur Serial Cisco
→ Propriétaire Cisco
→ Keepalive toutes les 10 secondes
→ Vérifie que le lien est toujours actif
```

### Keepalive HDLC
```
→ Messages envoyés toutes les 10 secondes
→ Si pas de réponse après 3 keepalives
  → ligne déclarée DOWN
→ Visible avec : debug serial interface
```

---

## 🖥️ Équipements

| Équipement | Modèle | Nom | Rôle |
|-----------|--------|-----|------|
| 🔀 Routeur | Cisco 2911 | R1 | DTE |
| 🔀 Routeur | Cisco 2911 | R2 | DCE |

---

## 🗺️ Topologie

```
[R1]──Se0/0/0──────────────Se0/0/0──[R2]
(DTE) 172.30.100.1    172.30.100.2  (DCE)
            172.30.100.0/30
            Encapsulation : HDLC
            Clock rate : 256 Kbps
```

<img width="1920" height="1080" alt="Lab06_HDLC_Encapsulation" src="https://github.com/user-attachments/assets/55e999d5-99ee-4838-96b3-5632c950aeb8" />


---

## 📊 Plan d'adressage

| Interface | IP | Réseau | Rôle | Routeur |
|-----------|-----|--------|------|---------|
| Se0/0/0 | 172.30.100.1 | 172.30.100.0/30 | DTE | R1 |
| Se0/0/0 | 172.30.100.2 | 172.30.100.0/30 | DCE | R2 |

---

## ⚙️ Configuration complète

### 🔧 Task 1 — Hostnames

```cisco
enable
configure terminal
hostname R1
end
```

```cisco
enable
configure terminal
hostname R2
end
```

---

### 🔧 Task 2 — Serial + Clock Rate

```cisco
! R1 (DTE)
enable
configure terminal
interface serial 0/0/0
no shutdown
exit
end
```

```cisco
! R2 (DCE)
enable
configure terminal
interface serial 0/0/0
clock rate 256000
no shutdown
exit
end
```

```cisco
! Vérifier DCE/DTE
R2# show controllers serial 0/0/0
R1# show controllers serial 0/0/0
```

---

### 🔧 Task 3 — IP + Vérifier HDLC

```cisco
! R1
enable
configure terminal
interface serial 0/0/0
ip address 172.30.100.1 255.255.255.252
no shutdown
exit
end
write
```

```cisco
! R2
enable
configure terminal
interface serial 0/0/0
ip address 172.30.100.2 255.255.255.252
clock rate 256000
no shutdown
exit
end
write
```

```cisco
! Vérifier HDLC
R1# show interfaces serial 0/0/0
```

**Résultat attendu :**
```
Serial0/0/0 is up, line protocol is up
  Encapsulation HDLC ✅
  Keepalive set (10 sec) ✅
```

---

### 🔧 Task 4 — Debug Keepalives

```cisco
R1# debug serial interface
```

**Résultat attendu :**
```
Serial0/0/0: HDLC myseq 1, mineseen 1,
yourseen 1, line up ✅
```

```cisco
! Désactiver debug
R1# no debug all
```

---

## 🧪 Tests

```cisco
R1# ping 172.30.100.2  ✅
R2# ping 172.30.100.1  ✅
```

---

## 💡 Points clés

| 🔑 Commande | 📖 Rôle |
|-------------|---------|
| `show interfaces serial 0/0/0` | Voir encapsulation HDLC |
| `show controllers serial 0/0/0` | Voir DCE ou DTE |
| `debug serial interface` | Voir keepalives HDLC |
| `no debug all` | Désactiver tous les debugs |
| `clock rate 256000` | 256 Kbps sur DCE |

---

## 👨‍💻 Auteur

**Urbain Sedami Landjidé**
🎓 Étudiant en 2ème année — Licence Professionnelle
📡 Réseaux Informatique Mobilité Sécurité (RMS)
🏫 Cisco Networking Academy
📍 Cotonou, Bénin 🇧🇯

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connecter-blue?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/urbain-sedami-landjide-9b49043a8/)

---

## 📄 Licence

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
