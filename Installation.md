## Dépendance
* ipython `2.3.0-2`

## Installation
L'installation de pyCAF est relativement simple : cloner le dépôt github, mettre en place le fichier de configuration d'ipython puis de mettre à jour le contenu de ce fichier.
<pre>
$ git clone https://github.com/maximeolivier/pyCAF.git̀
$ cp pyCAF/ressources/00-pyCAF.py ~/.ipython/profile_default/startup/
$ VAR=$(pwd)/pyCAF && print \"$VAR\" > /tmp/pycaf-tmp
$ VAR=$(sed 's/\//\\\//g' /tmp/pycaf-tmp)
$ CMD=\'s/sys.path.append(\"\\\/path\\\/to\\\/pyCAF\\\/repository\")/$(echo -e "sys.path.append(\"$VAR\")")/\'
$ FILE=$HOME"/.ipython/profile_default/startup/00-pyCAF.py"
$ echo $CMD $FILE | xargs sed
</pre>

