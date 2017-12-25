
1.yum install -y git
2.curl -L https://raw.githubusercontent.com/pyenv/pyenv-installer/master/bin/pyenv-installer | bash
3.cd /root/  vim [.bash_profile]
export PATH="~/.pyenv/bin:$PATH"
eval "$(pyenv init -)"
eval "$( pyenv virtualenv-init -)"
4.source ~/.bash_profile
-----------------------------------------------------
1.yum -y install gcc make patch gdbm-devel openssl-devel sqlite-devel readline-devel zlib-devel bzip2-devel
2.pyenv install 3.6.2

pyenv virtualenv 3.6.2 kk_env362
-----------------------------------------------------
pip install django==1.11
yum -y install tree
-----------------------------------------------------
pip install mysqlclient

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'cmdb',
        'USER': 'root',
        'PASSWORD': '4305201f0a6ed49e',
        'HOST': '127.0.0.1',
        'PORT': 3306,
        'CHARSET': 'utf8',
    }
}

mysql -> create database cmdb;

python manage.py check
--- System check identified no issues (0 silenced).
-----------------------------------------------------
python manage.py startapp user

【user/models.py】

class Question(models.Model):
    question_text = models.CharField(max_length=200)
    pub_date = models.DateTimeField('date published')


class Choice(models.Model):
    question = models.ForeignKey(Question)
    choice_text = models.CharField(max_length=200)
    votes = models.IntegerField(default=0)

【mysite/settings.py】

INSTALLED_APPS = (
    'user',
)

python manage.py makemigrations user
python manage.py sqlmigrate user 0001
python manage.py migrate

-----------------------------------------------------
Navcat for mysql

常规：
主机名或IP地址 localhost 
用户名、密码：数据库连接信息
SSH：
主机名或IP地址 180.76.239.231 
用户名、密码：服务器连接信息
-----------------------------------------------------

python manage.py shell

from user.models import Question, Choice
from django.utils import timezone

>>>Question.objects.all()
<QuerySet []>

# 新建：面向过程
>>>from django.utils import timezone
>>>w = Question.objects.create = Question(question_text="What's new?",pub_date=timezone.now())
>>>w.save() 

>>> Question.objects.all()
<QuerySet [<Question: Question object>]>

class Question(models.Model):
	# NOTE
	def __str__(self):
		return self.question_text
		
>>> Question.objects.all()
<QuerySet [<Question: What's new?>]>

# 新建：面向对象
>>> q = Question()
>>> q.question_text = "What's up?"
>>> q.pub_date = timezone.now()
>>> q.save()
>>> q.question_text
"What's up?"
>>> q.pub_date
datetime.datetime(2017, 12, 25, 5, 3, 11, 579898, tzinfo=<UTC>)

# 获取对象
>>> Question.objects.all()
<QuerySet [<Question: What's new?>, <Question: What's up?>]>
>>> Question.objects.all()[0]
<QuerySet [<Question: What's new?>>
>>> Question.objects.all()[1]
<QuerySet [<Question: What's up?>]>
>>> Question.objects.all()[:10]
<QuerySet [<Question: What's new?>, <Question: What's up?>]>

>>> Question.objects.get(question_text = "What's new?") # get只能获取一个对象
<QuerySet [<Question: What's new?>]>

>>> Question.objects.filter(question_text = "What's new?") # Question__exact = "What's new? 精确匹配
<QuerySet [<Question: What's new?>]>
>>> Question.objects.filter(question_text__iexact = "what's new?") # 不区分大小写
<QuerySet [<Question: What's new?>]>
>>> Question.objects.filter(question_text__contains = "What") # 文本包含
<QuerySet [<Question: What's new?>, <Question: What's up?>]>
>>> Question.objects.filter(question_text__icontains = "What") # 文本包含，且不区分大小写
<QuerySet [<Question: What's new?>, <Question: What's up?>]>
>>> Question.objects.filter(question_text__startswith='What') # 文本起始部分
<QuerySet [<Question: What's new?>, <Question: What's up?>]>

>>> Question.objects.filter(question_text__regex="^Wha")  # 正则表达式查询
<QuerySet [<Question: What's new?>, <Question: What's up?>]>
>>> Question.objects.filter(question_text__iregex="^Wha") # 正则表达式不区分大小写
<QuerySet [<Question: What's new?>, <Question: What's up?>]>

>>> Question.objects.exclude(question_text__contains="^Wha") # 排除包含 WZ 的Person对象

>>> Question.objects.filter(name__contains="abc").exclude(age=23)


>>> Question.objects.filter(pk=2)
<QuerySet [<Question: What's up?>]>


>>> Question.objects.all()
<QuerySet [<Question: What's new?>>
>>> qq = Question.object.filter()

-----------------------------------------------------

创建管理员，设置登录账号，密码
python manage.py createsuperuser
