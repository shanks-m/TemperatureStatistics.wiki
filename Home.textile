# 体温录入WIKI~
欢迎大家补充

分工，尽量全栈
* 业务：元杰
* 产品：晓哥
* UI：珺竹
*  测试：庄主兼任，全员测试
*  开发：李峰、尹海军、秦涛、朱学志、杨明

开发语言
python v3.6+

开发工具
* PyCharm

web框架
* Django

部署环境
* 阿里云
* apache+？
git账号
MeiXXD,HaijunYin,Shawn12138,infy001,junzhuZ

数据库信息

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'Temperatures',
        'USER': 'root',
        'PASSWORD': '1qaz@WSX',
        'HOST': '47.116.65.85',
        'PORT': '3306',
    }
}

[接口文档](https://kdocs.cn/l/sUNIz4k1J?f=130 [文档] 体温统计接口文档V1.0.docx)

* TODO list(20200216)
1)  登录页面优化（三个页面统一风格）(学志)
2）温度录入页面布局（三个页面统一风格）（杨明，学志，秦涛）
3）对话框页面布局优化（三个页面统一风格）(李峰)
4）增加标志位，指定人才能登录（尹海军、李峰）
5）线上环境部署（尹海军）
6）报表导出功能（庄主）
7）初始化脚本导入（杨明、庄主）
8)  手机端测试
9）session相关功能（服务端维护session）（尹海军）
10）debug开关（尹海军）
11）区分开发环境和正式环境（setting文件）


