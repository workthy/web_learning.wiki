# 股票数据来源

[量化投资者是如何获取实时行情数据的呢？](https://www.zhihu.com/question/27980657/answer/121985948)


## Tushare
[项目介绍及文档](http://tushare.waditu.com/index.html)

* 安装python
* 安装pip

[PIP_INSTALL_DOC](https://pip.pypa.io/en/latest/installing/)

* 安装tushare的依赖包

**windows**: 可能会依赖VcForPython27.msi。pip运行的时候，根据错误提示去找到vc环境进行编译。
pip install tushare之前还需要 pip install pandas/lxml/bokeh/astropy。
【注】python下pip install lxml可能有大坑，[解决办法参考知乎深海鱼的回答](https://www.zhihu.com/question/30047496)

**ununtu 14**: 用命令行sudo apt-get install python-pandas安装pandas而不是 pip install pandas

附： [pandas官网](http://pandas.pydata.org/pandas-docs/stable/install.html)

