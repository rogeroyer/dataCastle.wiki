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

