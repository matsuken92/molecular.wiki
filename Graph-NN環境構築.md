https://pytorch-geometric.readthedocs.io/en/latest/notes/installation.html

```
# sudo dpkg --configure -a
# sudo apt-get install gcc g++
pip install torch torchvision -U

pip install torch_geometric
pip install --verbose --no-cache-dir torch-scatter
pip install --verbose --no-cache-dir torch-sparse

# pip install torch_sparse
#conda install -y clang_osx-64 clangxx_osx-64 gfortran_osx-64
#git clone https://github.com/rusty1s/pytorch_scatter.git
#cd pytorch_scatter.git
#python setup.py install

conda install -c rdkit rdkit
pip install dscribe
```