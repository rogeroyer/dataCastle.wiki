### 示例

```python
import re
pattern = re.compile(u'0?(13|14|15|17|18)[0-9]{9}')
str = u'assdd18983168680dasda18983168680dasdf'
print(pattern.search(str))
```

### 输出结果
```python
<_sre.SRE_Match object; span=(5, 16), match='18983168680'>
```
