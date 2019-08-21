# numpyのインポートエラー対応

```
sudo apt-get install libatlas-base-dev

pip3でnumpy, matplotlibをインストールしている場合、これでオッケー。

pandasも入れたい時、pip3で入れるとコンパイルで死ぬので、pip3インストール分を抜き、aptの古いセットを入れる。
sudo pip3 uninstall numpy matplotlib
sudo apt-get install python3-pandas python3-numpy python3-matplotlib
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