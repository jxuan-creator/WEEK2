# 《R语言实战》第三版 第 3 章



## 0. 本章学习目标

学完本章后，应能完成以下数据管理任务：

1. 创建和修改数据框中的变量。
2. 对变量进行重编码，例如把特殊值 `99` 改成缺失值 `NA`。
3. 检测、统计和处理缺失值。
4. 把字符型日期转换为 R 的 `Date` 类型，并进行日期计算。
5. 在数值、字符、逻辑、因子、数据框等类型之间转换。
6. 对数据框按一个或多个变量排序。
7. 横向合并、纵向合并数据框。
8. 选取变量、删除变量、筛选观测值、随机抽样。
9. 使用 `dplyr` 进行更清晰的数据整理。
10. 使用 `sqldf` 通过 SQL 语句查询数据框。

---

## 1. 示例数据框：`leadership`

本章反复使用一个名为 `leadership` 的小数据框。为了方便练习，可以先写一个函数，每次需要恢复原始数据时重新生成一次。

```r
make_leadership <- function() {
  data.frame(
    manager = c(1, 2, 3, 4, 5),
    date    = c("10/24/08", "10/28/08", "10/1/08", "10/12/08", "5/1/09"),
    country = c("US", "US", "UK", "UK", "UK"),
    gender  = c("M", "F", "F", "M", "F"),
    age     = c(32, 45, 25, 39, 99),
    q1      = c(5, 3, 3, 3, 2),
    q2      = c(4, 5, 5, 3, 2),
    q3      = c(5, 2, 5, 4, 1),
    q4      = c(5, 5, 5, NA, 2),
    q5      = c(5, 5, 2, NA, 1)
  )
}

leadership <- make_leadership()
leadership
```

### 数据含义

| 变量 | 含义 |
|---|---|
| `manager` | 经理编号 |
| `date` | 评分日期，原始格式是字符型 |
| `country` | 国家，`US` 或 `UK` |
| `gender` | 性别，`M` 或 `F` |
| `age` | 年龄，其中 `99` 表示未知或无效值 |
| `q1` ~ `q5` | 5 个评分题目 |

---

## 2. 创建新变量

### 2.1 基本思路

创建新变量的通用形式是：

```r
数据框$新变量 <- 表达式
```

例如，计算 5 道题的总分和平均分：

```r
leadership <- make_leadership()

leadership$total_score <- leadership$q1 + leadership$q2 + leadership$q3 +
  leadership$q4 + leadership$q5

leadership$mean_score <- leadership$total_score / 5

leadership
```

### 2.2 使用 `transform()` 创建新变量

`transform()` 可以在一个函数里创建多个变量，写法更紧凑。

```r
leadership <- make_leadership()

leadership <- transform(
  leadership,
  total_score = q1 + q2 + q3 + q4 + q5,
  mean_score = (q1 + q2 + q3 + q4 + q5) / 5
)

leadership
```

### 2.3 忽略缺失值计算行总分和行均分

如果某一行的 `q4` 或 `q5` 是 `NA`，普通加法会让结果变成 `NA`。更稳妥的写法是使用 `rowSums()` 和 `rowMeans()`。

```r
leadership <- make_leadership()
qvars <- c("q1", "q2", "q3", "q4", "q5")

leadership$total_score_na_rm <- rowSums(leadership[qvars], na.rm = TRUE)
leadership$mean_score_na_rm <- rowMeans(leadership[qvars], na.rm = TRUE)

leadership
```

### 易错点

```r
total_score <- q1 + q2 + q3 + q4 + q5
```

这类代码通常会报错，因为 R 不知道 `q1` 在哪个数据框里。应使用 `leadership$q1`，或者在 `transform()`、`within()`、`dplyr::mutate()` 中引用变量。

---

## 3. 变量重编码

重编码是把变量中的旧值改成新值。常见用途包括：

- 把特殊值改为缺失值。
- 把连续型变量分组。
- 把缩写改成完整标签。

### 3.1 把 `age == 99` 改成缺失值

```r
leadership <- make_leadership()
leadership$age[leadership$age == 99] <- NA
leadership
```

### 3.2 根据年龄创建年龄组

```r
leadership <- make_leadership()

leadership <- within(leadership, {
  age[age == 99] <- NA
  agecat <- NA
  agecat[age < 35] <- "Young"
  agecat[age >= 35 & age < 55] <- "Middle"
  agecat[age >= 55] <- "Senior"
})

leadership
```

### 3.3 重编码字符变量

```r
leadership <- make_leadership()

leadership$gender <- ifelse(leadership$gender == "M", "Male", "Female")

leadership$country_full <- ifelse(
  leadership$country == "US", "United States",
  ifelse(leadership$country == "UK", "United Kingdom", leadership$country)
)

leadership
```

### 3.4 使用 `dplyr::recode()`

```r
library(dplyr)

leadership <- make_leadership()

leadership$gender <- recode(leadership$gender,
                            "M" = "Male",
                            "F" = "Female")

leadership
```

---

## 4. 变量重命名

### 4.1 使用 `names()` 查看变量名

```r
leadership <- make_leadership()
names(leadership)
```

### 4.2 重命名单个变量

```r
names(leadership)[2] <- "testDate"
leadership
```

### 4.3 批量重命名变量

```r
leadership <- make_leadership()
names(leadership)[6:10] <- c("item1", "item2", "item3", "item4", "item5")
leadership
```

### 4.4 使用 `dplyr::rename()`

推荐的现代写法是：

```r
library(dplyr)

leadership <- make_leadership()
leadership <- rename(leadership,
                     ID = manager,
                     sex = gender)
leadership
```

记忆方式：`新名字 = 旧名字`。

---

## 5. 缺失值处理

R 中的缺失值用 `NA` 表示。

### 5.1 检测缺失值

```r
y <- c(1, 2, 3, NA)
is.na(y)
```

检测数据框中部分变量的缺失值：

```r
leadership <- make_leadership()
is.na(leadership[, 6:10])
```

### 5.2 统计缺失值数量

每个变量的缺失值个数：

```r
colSums(is.na(leadership))
```

整个数据框的缺失值总数：

```r
sum(is.na(leadership))
```

### 5.3 计算时忽略缺失值

```r
x <- c(1, 2, NA, 3)

sum(x)
sum(x, na.rm = TRUE)
mean(x, na.rm = TRUE)
```

### 5.4 删除含缺失值的行

```r
leadership <- make_leadership()
complete_leadership <- na.omit(leadership)
complete_leadership
```

### 缺失值处理策略

| 任务 | 常用函数 |
|---|---|
| 检测是否缺失 | `is.na()` |
| 统计缺失个数 | `sum(is.na(x))`、`colSums(is.na(df))` |
| 计算时忽略缺失 | `na.rm = TRUE` |
| 删除含缺失的观测 | `na.omit()` |
| 把特殊值转为缺失 | `x[x == 特殊值] <- NA` |

---

## 6. 日期值处理

R 中日期最好转换成 `Date` 类型，而不是一直保留为字符型。

### 6.1 字符转日期

默认格式是 `yyyy-mm-dd`：

```r
mydates <- as.Date(c("2007-06-22", "2004-02-13"))
mydates
```

如果原始格式是 `mm/dd/yyyy`：

```r
strDates <- c("01/05/1965", "08/16/1975")
dates <- as.Date(strDates, "%m/%d/%Y")
dates
```

如果原始格式是 `mm/dd/yy`：

```r
leadership <- make_leadership()
leadership$date <- as.Date(leadership$date, "%m/%d/%y")
leadership
```

### 6.2 常用日期格式符

| 格式符 | 含义 | 示例 |
|---|---|---|
| `%Y` | 四位年份 | `2024` |
| `%y` | 两位年份 | `08` |
| `%m` | 月份数字 | `10` |
| `%d` | 日期数字 | `24` |
| `%B` | 月份完整名称 | `October` |
| `%A` | 星期完整名称 | `Friday` |

### 6.3 提取日期信息

```r
leadership <- make_leadership()
leadership$date <- as.Date(leadership$date, "%m/%d/%y")

leadership$year <- as.numeric(format(leadership$date, "%Y"))
leadership$month <- as.numeric(format(leadership$date, "%m"))
leadership$weekday <- weekdays(leadership$date)

leadership
```

### 6.4 日期差值

```r
startdate <- as.Date("2020-02-13")
enddate <- as.Date("2021-01-22")
enddate - startdate
```

使用 `difftime()` 指定单位：

```r
today <- Sys.Date()
dob <- as.Date("1956-10-12")
difftime(today, dob, units = "weeks")
```

---

## 7. 类型转换

### 7.1 判断类型

```r
a <- c(1, 2, 3)

is.numeric(a)
is.vector(a)
is.character(a)
```

### 7.2 转换类型

```r
a <- as.character(a)
a

is.character(a)
is.numeric(a)
```

### 7.3 常用判断和转换函数

| 判断函数 | 转换函数 |
|---|---|
| `is.numeric()` | `as.numeric()` |
| `is.character()` | `as.character()` |
| `is.vector()` | `as.vector()` |
| `is.matrix()` | `as.matrix()` |
| `is.data.frame()` | `as.data.frame()` |
| `is.factor()` | `as.factor()` |
| `is.logical()` | `as.logical()` |

### 易错点

把字符型转换成数值型时，如果字符不能解释成数字，会产生 `NA`。

```r
as.numeric(c("1", "2", "abc"))
```

---

## 8. 数据排序

### 8.1 按一个变量升序排序

```r
leadership <- make_leadership()
newdata <- leadership[order(leadership$age), ]
newdata
```

### 8.2 按多个变量排序

先按 `gender` 升序，再按 `age` 升序：

```r
newdata <- leadership[order(leadership$gender, leadership$age), ]
newdata
```

先按 `gender` 升序，再按 `age` 降序：

```r
newdata <- leadership[order(leadership$gender, -leadership$age), ]
newdata
```

### 8.3 使用 `dplyr::arrange()` 排序

```r
library(dplyr)

leadership <- make_leadership()
leadership <- mutate(leadership,
                     total_score = rowSums(across(q1:q5), na.rm = TRUE))

leadership_sorted <- arrange(leadership, country, desc(total_score))
leadership_sorted
```

---

## 9. 数据集的合并

### 9.1 横向合并：`merge()`

按共同键变量合并两个数据框。

```r
leadership <- make_leadership()

dept <- data.frame(
  manager = c(1, 2, 3, 4, 5),
  department = c("Sales", "HR", "IT", "Finance", "Marketing")
)

leadership_dept <- merge(leadership, dept, by = "manager")
leadership_dept
```

按多个键合并：

```r
# merge(dataframeA, dataframeB, by = c("ID", "Country"))
```

### 9.2 横向拼接：`cbind()`

`cbind()` 要求行数一致，通常适合简单拼列。

```r
score_level <- data.frame(level = c("A", "B", "A", "C", "C"))
cbind(leadership, score_level)
```

### 9.3 纵向合并：`rbind()`

用于把结构相同的数据框按行追加。

```r
leadership <- make_leadership()

new_manager <- data.frame(
  manager = 6,
  date = "6/1/09",
  country = "US",
  gender = "M",
  age = 41,
  q1 = 4,
  q2 = 4,
  q3 = 5,
  q4 = 4,
  q5 = 5
)

leadership_plus <- rbind(leadership, new_manager)
leadership_plus
```

### 合并函数对比

| 函数 | 用途 | 注意点 |
|---|---|---|
| `merge()` | 按键变量横向合并 | 适合有共同 ID 的数据框 |
| `cbind()` | 直接按列拼接 | 两个对象行数应一致 |
| `rbind()` | 按行追加 | 变量名和变量类型应一致 |

---

## 10. 切分数据集

切分数据集包括选列、删列、选行、随机抽样等。

### 10.1 选取变量

使用列编号：

```r
leadership <- make_leadership()
newdata <- leadership[, c(6:10)]
newdata
```

使用变量名：

```r
vars <- c("q1", "q2", "q3", "q4", "q5")
newdata <- leadership[, vars]
newdata
```

更简洁的写法：

```r
newdata <- leadership[vars]
newdata
```

使用 `paste()` 批量生成变量名：

```r
myvars <- paste("q", 1:5, sep = "")
newdata <- leadership[myvars]
newdata
```

### 10.2 删除变量

方法一：用 `%in%` 找到要删除的变量。

```r
myvars <- names(leadership) %in% c("q3", "q4")
newdata <- leadership[!myvars]
newdata
```

方法二：用负列号。

```r
newdata <- leadership[c(-8, -9)]
newdata
```

方法三：把变量设为 `NULL`。

```r
leadership_tmp <- make_leadership()
leadership_tmp$q3 <- leadership_tmp$q4 <- NULL
leadership_tmp
```

### 10.3 选取观测值

选择第 1 到第 3 行：

```r
leadership <- make_leadership()
newdata <- leadership[1:3, ]
newdata
```

选择 30 岁以上男性：

```r
newdata <- leadership[leadership$gender == "M" & leadership$age > 30, ]
newdata
```

选择特定日期范围：

```r
leadership <- make_leadership()
leadership$date <- as.Date(leadership$date, "%m/%d/%y")

startdate <- as.Date("2009-01-01")
enddate <- as.Date("2009-12-31")

newdata <- leadership[which(leadership$date >= startdate &
                              leadership$date <= enddate), ]
newdata
```

### 10.4 使用 `subset()`

```r
leadership <- make_leadership()

newdata <- subset(leadership,
                  age >= 35 | age < 23,
                  select = c(q1, q2, q3, q4))
newdata
```

```r
newdata <- subset(leadership,
                  gender == "M" & age > 25,
                  select = gender:q4)
newdata
```

### 10.5 随机抽样

```r
leadership <- make_leadership()

set.seed(123)
mysample <- leadership[sample(1:nrow(leadership), 3, replace = FALSE), ]
mysample
```

说明：

- `set.seed()` 用于固定随机结果，方便复现。
- `sample(1:nrow(leadership), 3)` 表示从行号中随机抽取 3 个。
- `replace = FALSE` 表示不放回抽样。

---

## 11. 使用 `dplyr` 操作数据框

`dplyr` 适合写出更清晰、可读性更强的数据整理流程。

安装并加载：

```r
install.packages("dplyr")
library(dplyr)
```

### 11.1 常用函数

| 函数 | 用途 |
|---|---|
| `mutate()` | 创建或修改变量 |
| `recode()` | 重编码变量值 |
| `rename()` | 重命名变量 |
| `arrange()` | 排序 |
| `select()` | 选择变量 |
| `filter()` | 筛选观测 |
| `%>%` | 管道操作符，把上一步结果传给下一步 |

### 11.2 `mutate()` 创建变量

```r
library(dplyr)

leadership <- make_leadership()

leadership <- mutate(
  leadership,
  total_score = q1 + q2 + q3 + q4 + q5,
  mean_score = total_score / 5
)

leadership
```

如果希望忽略 `NA`：

```r
leadership <- make_leadership()

leadership <- leadership %>%
  mutate(
    total_score = rowSums(across(q1:q5), na.rm = TRUE),
    mean_score = rowMeans(across(q1:q5), na.rm = TRUE)
  )

leadership
```

### 11.3 `filter()` 筛选行

```r
leadership_men_high <- filter(leadership,
                              gender == "M" & total_score > 10)
leadership_men_high
```

### 11.4 `select()` 选择列

```r
leadership_ratings <- select(leadership, manager, mean_score)
leadership_ratings
```

选择连续列：

```r
leadership_subset <- select(leadership, manager, country:age, starts_with("q"))
leadership_subset
```

删除列：

```r
leadership_subset <- select(leadership, -gender, -age)
leadership_subset
```

### 11.5 `arrange()` 排序

```r
leadership_sorted <- arrange(leadership, gender, desc(total_score))
leadership_sorted
```

### 11.6 管道写法

不使用管道时：

```r
high_potentials <- filter(leadership, total_score > 10)
high_potentials <- select(high_potentials, manager, country, mean_score)
high_potentials <- arrange(high_potentials, country, mean_score)
high_potentials
```

使用管道后：

```r
high_potentials <- leadership %>%
  filter(total_score > 10) %>%
  select(manager, country, mean_score) %>%
  arrange(country, mean_score)

high_potentials
```

### 11.7 一个完整的 `dplyr` 清洗流程

```r
library(dplyr)

leadership <- make_leadership()

clean_high_dplyr <- leadership %>%
  mutate(
    date = as.Date(date, "%m/%d/%y"),
    age = ifelse(age == 99, NA, age),
    gender = recode(gender, "M" = "Male", "F" = "Female"),
    mean_score = rowMeans(data.frame(q1, q2, q3, q4, q5), na.rm = TRUE)
  ) %>%
  filter(!is.na(age), mean_score >= 4) %>%
  select(manager, date, country, gender, age, mean_score) %>%
  arrange(desc(mean_score))

clean_high_dplyr
```

---

## 12. 使用 SQL 语句操作数据框

`sqldf` 可以让我们用 SQL 语句查询 R 数据框。

安装并加载：

```r
install.packages("sqldf")
library(sqldf)
```

### 12.1 查询 `mtcars`

```r
library(sqldf)

newdf <- sqldf("select * from mtcars where carb=1 order by mpg",
               row.names = TRUE)
newdf
```

### 12.2 分组汇总

```r
sqldf("select avg(mpg) as avg_mpg, avg(disp) as avg_disp, gear
      from mtcars
      where cyl in (4, 6)
      group by gear")
```

### 12.3 查询 `leadership`

```r
leadership <- make_leadership()

avg_age_sql <- sqldf("select country, gender, avg(age) as avg_age
                     from leadership
                     where age <> 99
                     group by country, gender")

avg_age_sql
```

---

## 13. 综合清洗模板

这是本章内容的综合应用：日期转换、缺失值处理、重编码、创建变量、筛选和排序。

### 13.1 基础 R 写法

```r
leadership <- make_leadership()
qvars <- c("q1", "q2", "q3", "q4", "q5")

leadership$date <- as.Date(leadership$date, "%m/%d/%y")
leadership$age[leadership$age == 99] <- NA
leadership$gender <- ifelse(leadership$gender == "M", "Male", "Female")
leadership$mean_score <- rowMeans(leadership[qvars], na.rm = TRUE)

clean_high <- leadership[
  !is.na(leadership$age) & leadership$mean_score >= 4,
  c("manager", "date", "country", "gender", "age", "mean_score")
]

clean_high <- clean_high[order(-clean_high$mean_score), ]
clean_high
```

### 13.2 封装成函数

```r
clean_leadership <- function(data) {
  qvars <- c("q1", "q2", "q3", "q4", "q5")
  data$date <- as.Date(data$date, "%m/%d/%y")
  data$age[data$age == 99] <- NA
  data$gender <- ifelse(data$gender == "M", "Male", "Female")
  data$mean_score <- rowMeans(data[qvars], na.rm = TRUE)
  data <- data[c("manager", "date", "country", "gender", "age", "mean_score")]
  return(data)
}

leadership_clean <- clean_leadership(make_leadership())
leadership_clean
```

### 13.3 根据平均分生成评级

```r
leadership <- clean_leadership(make_leadership())

leadership$rating <- NA
leadership$rating[leadership$mean_score >= 4.5] <- "Excellent"
leadership$rating[leadership$mean_score >= 3.5 & leadership$mean_score < 4.5] <- "Good"
leadership$rating[leadership$mean_score < 3.5] <- "Needs Improvement"

leadership
```

---

## 14. 本章常见错误与排查方法

### 14.1 找不到对象

错误示例：

```r
q1 + q2 + q3
```

原因：R 不知道 `q1` 来自哪个数据框。

解决：

```r
leadership$q1 + leadership$q2 + leadership$q3
```

或使用：

```r
transform(leadership, total = q1 + q2 + q3)
```

### 14.2 计算结果出现 `NA`

原因：参与计算的变量中有缺失值。

解决：

```r
sum(x, na.rm = TRUE)
mean(x, na.rm = TRUE)
rowSums(df[qvars], na.rm = TRUE)
rowMeans(df[qvars], na.rm = TRUE)
```

### 14.3 日期转换后出现 `NA`

原因：`as.Date()` 的格式参数和原始字符串不匹配。

示例：

```r
as.Date("10/24/08", "%m/%d/%y")
```

不要写成：

```r
as.Date("10/24/08", "%Y-%m-%d")
```

### 14.4 合并失败或结果行数异常

检查：

```r
names(dataframeA)
names(dataframeB)
str(dataframeA)
str(dataframeB)
```

重点看：

- 共同键变量是否存在。
- 键变量类型是否一致。
- 是否存在重复 ID。
- 是否应该使用 `all = TRUE` 保留未匹配行。

### 14.5 `dplyr` 函数不能使用

先确认是否安装并加载：

```r
install.packages("dplyr")
library(dplyr)
```

---

## 15. 练习题索引

建议顺序：先看题目自己写，再运行参考答案。

| 编号 | 练习主题 | 核心函数或语法 |
|---|---|---|
| 1 | 创建总分和均分 | `$`、加法 |
| 2 | 忽略缺失值计算 | `rowSums()`、`rowMeans()` |
| 3 | 年龄重编码 | `within()`、条件索引 |
| 4 | 字符变量重编码 | `ifelse()` |
| 5 | 缺失值统计 | `is.na()`、`colSums()` |
| 6 | 删除缺失行 | `na.omit()` |
| 7 | 日期转换与提取 | `as.Date()`、`format()`、`weekdays()` |
| 8 | 排序 | `order()` |
| 9 | 选取变量 | `df[c(...)]` |
| 10 | 删除变量 | `NULL`、负下标 |
| 11 | 筛选观测 | `subset()` |
| 12 | 随机抽样 | `sample()`、`set.seed()` |
| 13 | 横向合并 | `merge()` |
| 14 | 纵向合并 | `rbind()` |
| 15 | 类型转换 | `str()`、`as.character()`、`as.numeric()` |
| 16 | 基础 R 综合清洗 | 日期、缺失、筛选、排序 |
| 17 | `dplyr` 综合清洗 | `%>%`、`mutate()`、`filter()` |
| 18 | SQL 查询 | `sqldf()` |
| 19 | 封装清洗函数 | `function()` |
| 20 | 生成评级变量 | 条件赋值 |

---

## 16. 复习清单

用下面的问题自测：

- 能否解释 `$`、`[]`、`[,]` 在数据框中的作用？
- 能否把特殊值 `99` 改为 `NA`？
- 能否区分 `sum(x)` 和 `sum(x, na.rm = TRUE)`？
- 能否把 `"10/24/08"` 转换为 `Date` 类型？
- 能否用 `order()` 完成多变量排序？
- 能否用 `merge()` 按 ID 合并两个数据框？
- 能否用 `subset()` 或 `filter()` 筛选符合条件的行？
- 能否用 `dplyr` 管道写出完整的数据清洗流程？
- 能否用 `sqldf()` 写一个简单的 `select ... where ... group by ...` 查询？

---

## 17. 记忆模板

### 创建变量

```r
df$newvar <- 表达式
```

### 条件重编码

```r
df$x[df$x == 旧值] <- 新值
```

### 缺失值统计

```r
sum(is.na(df))
colSums(is.na(df))
```

### 日期转换

```r
df$date <- as.Date(df$date, "原始日期格式")
```

### 排序

```r
df_sorted <- df[order(df$x), ]
df_sorted <- df[order(df$group, -df$score), ]
```

### 筛选行和列

```r
newdf <- df[df$x > 10, c("id", "x", "y")]
```

### `dplyr` 管道

```r
df_new <- df %>%
  mutate(...) %>%
  filter(...) %>%
  select(...) %>%
  arrange(...)
```

### SQL 查询

```r
sqldf("select groupvar, avg(x) as mean_x
      from df
      where x is not null
      group by groupvar")
```

---


