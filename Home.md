**git push**

git push ssh://<ID>@<host>/project

git log --abbrev-commit

git 

===
**add new remote to track**

git remote add leon_serv_cb2 ssh://leon_jeng@SSD-Context/media/one_t_01/one_t_dir/iot_cb2

git remote -v

`leon_serv_cb2   ssh://leon_jeng@SSD-Context/media/one_t_01/one_t_dir/iot_cb2 (fetch)`

`leon_serv_cb2   ssh://leon_jeng@SSD-Context/media/one_t_01/one_t_dir/iot_cb2 (push)`

`origin  ssh://skies_lee@tpe.git.htc.com:29419/gpd/ineda/cb2 (fetch)`

`origin  ssh://skies_lee@tpe.git.htc.com:29419/gpd/ineda/cb2 (push)`

git fetch leon_serv_cb2


===
**Find string**

grep -InrH ix_mdelay *

**Replace text multiple files**

grep -rlI m_delay * | xargs sed -i 's/m_delay/ix_mdealy/g'


== GDB ==
find address of symbols
p &xxx
info address xxx