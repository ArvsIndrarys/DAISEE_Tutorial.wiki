Cette page va décrire la mise en place d'une blockchain locale utilisant le client Parity ainsi qu'une application de DAISEE sur un Raspberry Pi 3. 
 
## Configuration de Parity  
Pour des raisons de test ainsi que de ressources, le consensus utilisé au sein de la blockchain locale sera un [Proof-of-Authority](https://github.com/paritytech/parity/wiki/Proof-of-Authority-Chains).  
> \[Consensus\] : le consensus correspond à comment les noeuds de la blockchain vont autoriser les transactions ainsi que se partager le ledger.  
> \[Proof-of-Authority\]  : Contrairement au minage du Bitcoin qui consomme énormément de ressources en faisant résoudre par les noeuds des problèmes mathématiques ayant une difficulté arbitraire, PoA (Proof Of Authority) sélectionne parmi les noeuds participants des validateurs. Ces derniers se mettront d'accord pour accepter les transactions, empêcher les fraudes et sécuriser la blockchain. Pour une chaine privée dont on est sûr de la confiance que l'on peut apporter à ces noeuds, ce mécanisme est le plus simple à utiliser et à vérifier.  
 
La configuration de Parity est très simple car elle ne nécessite que deux fichers de configuration :   
- L'un pour configurer le comportement local du noeud, nommé **config.toml**  
- L'autre pour configurer la chaine à laquelle le noeud se connecte, nommé **demo-spec.json**  
  
> **Le fichier json configurant la chaine, tous les noeuds devront avoir à chaque instant exactement le même pour fonctionner et intéragir correctement.**  
   
### Initialisation des fichiers de configuration  

Tous les fichiers seront créés dans le répertoire `/home/pi/DAISEE`. Pour ce faire, connectez vous en ssh sur le raspberry qui vous est associé via Putty.  
La connexion effectuée, effectuez la commande `cd DAISEE`. Ceci fait, tapez `nano demo-spec.json` puis collez le code suivant :  
```
{      
    "name": "DemoPoA",
    "engine": {
        "authorityRound": {
            "params": {
                "gasLimitBoundDivisor": "0x400",
                "stepDuration": "5",
                "validators" : {
                    "list": []
                }
            }
        }
    },
    "params": {
        "maximumExtraDataSize": "0x20",
        "minGasLimit": "0x1388",
        "networkID" : "0x2323"
    },
    "genesis": {
        "seal": {
            "authorityRound": {
                "step": "0x0",
                "signature": "0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
            }
        },
        "difficulty": "0x20000",
        "gasLimit": "0x5B8D80"
    },
    "accounts": {
        "0x0000000000000000000000000000000000000001": { "balance": "1", "builtin": { "name": "ecrecover", "pricing": { "linear": { "base": 3000, "word": 0 } } } },
        "0x0000000000000000000000000000000000000002": { "balance": "1", "builtin": { "name": "sha256", "pricing": { "linear": { "base": 60, "word": 12 } } } },
        "0x0000000000000000000000000000000000000003": { "balance": "1", "builtin": { "name": "ripemd160", "pricing": { "linear": { "base": 600, "word": 120 } } } },
        "0x0000000000000000000000000000000000000004": { "balance": "1", "builtin": { "name": "identity", "pricing": { "linear": { "base": 15, "word": 3 } } } }
    }
}
```
*Pour coller du texte dans un terminal, tapez shift+ctrl+v au lieu de ctrl+v*  
  
Ensuite, enregistrez le fichier avec ctrl+o puis 'Enter', puis quittez nano avec ctrl+x.  
  
Editons alors `config.toml` de la même manière en exécutant `nano config.toml` puis en collant le code suivant :  
```
[parity]
chain = "demo-spec.json"
base_path = "/home/pi/DAISEE/parity"
[network]
port = 30300
[rpc]
port = 8540
apis = ["web3", "eth", "net", "personal", "parity", "parity_set", "traces", "rpc", "parity_accounts"]
[ui]
port = 8180
interface = "0.0.0.0"
[websockets]
port = 8450
[ipc]
disable = true
```
Une fois ceci fait, Parity est (presque) entièrement configuré !  

### Lancement de Parity  

Pour lancer Parity, exécutons la commande `parity -c config.toml --unsafe-expose`. Nous devons obtenir le résultat suivant :  
 
![noderunning](https://framapic.org/kGrNa8b41vVn/io7pi2l3DDMY)
 
Laissez le terminal tel quel puis ouvrez votre navigateur à l'adresse http://**<ip_raspberry>**:8180. Pour trouver l'adresse de votre raspberry, il est indiqué à la fin de la ligne *Public node URL* dans le terminal (192.168.1.xx).
![](https://framapic.org/Fmlke1ALWYh3/aN9S5i0XaLRW)  

A partir d'ici il y a deux cas de figures :
- soit une fenêtre présentant Parity s'est affichée, auquel cas vous serez guidé jusqu'à la création de votre premier compte.
- soit vous êtes sur l'UI sans avoir créé votre premier compte, ce que vous allez faire en allant dans l'onglet 'Accounts' et en cliquant sur "ACCOUNT", "New account".
- soit une fenêtre vous demandant d'entrer un token s'est affiché. Dans ce dernier cas, vous allez établir une nouvelle connexion SSH sur le raspberry puis `cd DAISEE` et `parity signer new-token -c config.toml`. Cette dernière commande affichant sur la dernière ligne le token que vous allez copier (shift+ctrl+v dans un terminal) puis coller dans le champ demandant le token.

> Pour la création du compte, n'oubliez pas de mettre un mot de passe simple ainsi que de garder la phrase de récupération, elle est demandée par la suite.
