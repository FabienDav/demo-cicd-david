## TP 07
# Etape 2
| Run     | Heure | Durée | Lien du run |
| ------- |-------|-------| ----------- |
| prévu   | 11h   | 2s    | —           |
| 1er run | 11h20 | 11s   |     https://github.com/FabienDav/demo-cicd-david/actions/runs/49516994179        |
| 2e run  | 11h30 | 32s   |      https://github.com/FabienDav/demo-cicd-david/actions/runs/49518366187       |

# Etape 3
Prédiction : build 25 marchera mais pas build 21 (car on dit qu'on build en 25)
Run 4 (en 21) : OK
Run 5 (en 25) : NOK
Erreur :
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.15.0:compile (default-compile) on project demo-cicd: Fatal error compiling: error: release version 25 not supported -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoExecutionException
Error: Process completed with exit code 1.

Repassage à la normale

# Etape 4
On met le if dans ci.yml

## TP 08
# Etape 2
Ajout de NextMajor + ces tests

# Etape 3
![img_2.png](img_2.png)

# Etape 4
On ajoute des tests et tout, des checkstyles, on modifie ci

# Etape 7
- ![img.png](img.png)
- ![img_1.png](img_1.png)