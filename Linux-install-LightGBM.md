## 安装lightgbm  
- git clone --recursive https://github.com/Microsoft/LightGBM  

- 执行以下命令
```shell
cd LightGBM  
mkdir build  
cd build  
cmake ..   
```
- 执行到这一步会出错,执行以下命令：
> cmake -DCMAKE_CXX_COMPILER=g++ -DCMAKE_C_COMPILER=gcc ..
- 或者在当前用户的环境变量配置文件（~/.bashrc）里添加如下语句：
> export CC="/opt/rh/devtoolset-4/root/usr/bin/gcc"
> 
> export CXX="/opt/rh/devtoolset-4/root/usr/bin/g++"

- 再执行以下命令
> make -j   
  
### 安装python package  
```shell
cd python-package  
python setup.py install   
```
  
### 测试安装结果  
```shell
cd examples/python-guide  
python simple_example.py 
```

