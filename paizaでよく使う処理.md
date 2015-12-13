## 複数行の入力を受け取る

```
lines = $stdin.read.split(?\n).map(&:to_i)
```