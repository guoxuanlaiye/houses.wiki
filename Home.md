### Python3 + Scrapy + sqlalchemy(MySQL)

### 使用时需要根据查询的城市进行修改
1、
  start_urls：修改为对应城市的第一页；
  allowed_domains：修改为对应的域名
2、
  数据库表名修改：sql.py中Houses类__tablename__属性
3、
  数据库engine根据实际情况配置