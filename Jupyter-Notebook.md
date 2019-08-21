# numpyのインポートエラー対応

```
sudo apt-get install libatlas-base-dev

pip3でnumpy, matplotlibをインストールしている場合、これでオッケー。
sudo apt-get install python3-pandas
pip3インストール分を抜かなくても、numpy 1.17.0, matplotlib 3.0.3, pandas 0.19.2でいける模様。

pandasをpip3で入れるとコンパイルで死ぬ。40分かかっても終了しない。

うーむ。aptのmu-editorとnumpy, matplotlibはセットだな。
mu-editor (1.0.2+dfsg~uflash-1~bpo9)
python3-numpy (1:1.12.1-3)
python3-matplotlib (2.0.0+dfsg1-2)

だが、mu-editorのREPLは、numpy 1.17.0, matplotlib 3.0.3でも使えている。。
```


# install/config

```
sudo pip3 install jupyter
mkdir /home/pi/Documents/jupyter_notebook
jupyter notebook --generate-config

```

# setting

```
nano /home/pi/.jupyter/jupyter_notebook_config.py

c.NotebookApp.ip = '0.0.0.0'
c.NotebookApp.notebook_dir = '/home/pi/Documents/jupyter_notebook'
c.NotebookApp.port = 8888

```

mac
```
c.NotebookApp.notebook_dir = '/Users/tsuji/Documents/jupyter_notebook'
```

# password生成

```
jupyter notebook password
Enter password:
Verify password:
[NotebookPasswordApp] Wrote hashed password to /home/pi/.jupyter/jupyter_notebook_config.json
```

# start

```
jupyter notebook

```


# Jupyter Labもそろそろ使えるかな

```
sudo pip3 install jupyterlab

jupyter lab

notebookと併用できる模様
```