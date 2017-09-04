Welcome to the HC wiki!

### 사전 PKG 설치, DNS설정
    yum install zlib zlib-devel
    yum install openssl openssl-devel
    yum install unixODBC unixODBC-devel
    yum install mysql-connector-odbc

### ODBC DSN 설정
<pre><code>[vicsps1_@root:/nas/HC]$ odbcinst -j
unixODBC 2.3.2
DRIVERS............: /usr/local/etc/odbcinst.ini
SYSTEM DATA SOURCES: /usr/local/etc/odbc.ini
FILE DATA SOURCES..: /usr/local/etc/ODBCDataSources
USER DATA SOURCES..: /root/.odbc.ini
SQLULEN Size.......: 8
SQLLEN Size........: 8
SQLSETPOSIROW Size.: 8
</code></pre>

<pre><code>[vicomp_@vic:~]$ sudo vi /etc/odbc.ini
[mysql]
Driver = /usr/lib64/libmyodbc5a.so
Description = ODBC for MySQL
Server = localhost
Socket = /var/lib/mysql/mysql.sock
User = vic-user
Password = my-user1
Port = 3306
Database = VIC
</code></pre>

### pip, 파이선 패키지 다운로드를 위해 dns 설정필요
<pre><code>[vicomp_@vic:/nas/HC/PYTHON2.7]$ <b>vi /etc/resolv.conf</b>
nameserver 168.126.63.1
</code></pre>

### python install
www.python.org 에서 2.7 최신버전 다운
<pre><code>[vicomp_@vic:/nas/HC/tmp]$ <b>wget https://www.python.org/ftp/python/2.7.13/Python-2.7.13.tgz</b>
--2017-06-14 16:43:51--  https://www.python.org/ftp/python/2.7.13/Python-2.7.13.tgz
Resolving www.python.org... 151.101.72.223, 2a04:4e42:11::223
Connecting to www.python.org|151.101.72.223|:443... connected.
HTTP request sent, awaiting response... 200 OK
ength: 17076672 (16M) [application/octet-stream]
Saving to: \`Python-2.7.13.tgz\'

100%[===================================================>] 17,076,672  6.46M/s   in 2.5s    

2017-06-14 16:43:56 (6.46 MB/s) - `Python-2.7.13.tgz' saved [17076672/17076672]</code></pre>

파이썬 Source Compile & Install
<pre><code>[vicomp_@vic:/nas/HC/tmp]$ <b>tar xvfpz Python-2.7.13.tgz</b>
[vicomp_@vic:/nas/HC/tmp]$ <b>cd Python-2.7.13</b>
[vicomp_@vic:/nas/HC/tmp/Python-2.7.13]$ <b>configure --prefix=/nas/HC/PYTHON2.7.13</b>
[vicomp_@vic:/nas/HC/tmp/Python-2.7.13]$ <b>make install</b>
[vicomp_@vic:/nas/HC/tmp/Python-2.7.13]$ <b>ln -s /nas/HC/PYTHON2.7.13 /nas/HC/PYTHON2.7</b></code></pre>

### pip 설치
pip : 파이선 패키지 관리지
RHEL ==> yum, Python ==> pip

1. pip 설치에 필요한 get-pip.py 다운로드
<pre><code>[vicomp_@vic:/nas/HC/PYTHON2.7]$ <b>cd bin</b>
[vicomp_@vic:/nas/HC/PYTHON2.7/bin]$ <b>wget https://bootstrap.pypa.io/get-pip.py</b>
--2017-06-14 15:23:15--  https://bootstrap.pypa.io/get-pip.py
Resolving bootstrap.pypa.io... 151.101.72.175
Connecting to bootstrap.pypa.io|151.101.72.175|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 1595408 (1.5M) [text/x-python]
Saving to: 'get-pip.py'

100%[==================================================>] 1,595,408   4.50M/s   in 0.3s

2017-06-14 15:23:15 (4.50 MB/s) - 'get-pip.py' saved [1595408/1595408]

[vicomp_@vic:/nas/HC/PYTHON2.7/bin]$ <b>ls</b>
2to3*       idle*   python@         python2@         python2.7*         smtpd.py*
get-pip.py  pydoc*  python-config@  python2-config@  python2.7-config*
</code></pre>

2. get-pip.py 를 이용하여 pip 설치
>실행 시 에러가 발생한다면 사전패키지가 설치되어 있는지 확인
>없으면 설치 후 파이선 재설치 필요함
<pre><code>[vicomp_@vic:/nas/HC/PYTHON2.7/bin]$ <b>./python get-pip.py</b>
Collecting pip
  Downloading pip-9.0.1-py2.py3-none-any.whl (1.3MB)
    100% |################################| 1.3MB 706kB/s 
Collecting setuptools
  Downloading setuptools-36.0.1-py2.py3-none-any.whl (476kB)
    100% |################################| 481kB 1.6MB/s 
Collecting wheel
  Downloading wheel-0.29.0-py2.py3-none-any.whl (66kB)
    100% |################################| 71kB 5.3MB/s 
Installing collected packages: pip, setuptools, wheel
Successfully installed pip-9.0.1 setuptools-36.0.1 wheel-0.29.0
[vicomp_@vic:/nas/HC/PYTHON2.7/bin]$ ls pip
pip*
</code></pre>

### python 패키지 설치
>pip 사용법 : pip install '패키지명', pip uninstall '패키지명'
>점검툴에 필요한 패키지 : psutil, pyodbc, python-daemon, xlsxwriter
```
[vicomp_@vic:/nas/HC/PYTHON2.7/bin]$ ./pip install pyodbc
Collecting pyodbc
  Downloading pyodbc-4.0.16.tar.gz (204kB)
    100% |################################| 204kB 3.0MB/s 
Building wheels for collected packages: pyodbc
  Running setup.py bdist_wheel for pyodbc ... done
  Stored in directory: /home/vic/.cache/pip/wheels/7f/de/6f/80f0490adff51f1e2311b6a5a16fdadbb07850ca2c51a7ad58
Successfully built pyodbc
Installing collected packages: pyodbc
Successfully installed pyodbc-4.0.16

[vicomp_@vic:/nas/HC/PYTHON2.7/bin]$ ./pip install psutil
Collecting psutil
  Downloading psutil-5.2.2.tar.gz (348kB)
    100% |################################| 358kB 1.6MB/s 
Building wheels for collected packages: psutil
  Running setup.py bdist_wheel for psutil ... done
  Stored in directory: /home/vic/.cache/pip/wheels/65/e8/6f/b3fa73e0b422fab906cd67e8446901b27c2769a29890151135
Successfully built psutil
Installing collected packages: psutil
Successfully installed psutil-5.2.2

[vicomp_@vic:/nas/HC/PYTHON2.7/bin]$ ./pip install python-daemon
Collecting python-daemon
  Downloading python_daemon-2.1.2-py2.py3-none-any.whl
Collecting docutils (from python-daemon)
  Downloading docutils-0.13.1-py2-none-any.whl (537kB)
    100% |################################| 542kB 750kB/s 
Collecting lockfile>=0.10 (from python-daemon)
  Downloading lockfile-0.12.2-py2.py3-none-any.whl
Requirement already satisfied: setuptools in /nas/HC/PYTHON2.7.13/lib/python2.7/site-packages (from python-daemon)
Installing collected packages: docutils, lockfile, python-daemon
Successfully installed docutils-0.13.1 lockfile-0.12.2 python-daemon-2.1.2

D:\HC\PYTHON2.7\Scripts>pip install xlsxwriter
Collecting xlsxwriter
  Downloading XlsxWriter-0.9.8-py2.py3-none-any.whl (137kB)
    100% |################################| 143kB 839kB/s
Installing collected packages: xlsxwriter
Successfully installed xlsxwriter-0.9.8
```