# Lab3 傻瓜式使用方法

## 1. 确认 Docker 容器

在 Windows PowerShell 里执行：

```powershell
docker ps
```

需要看到名为 `pony_compiler` 的容器正在运行，并且镜像为 `jason0048/pony_compiler:2024`。

如果容器没启动：

```powershell
docker start pony_compiler
```

进入容器：

```powershell
docker exec -it pony_compiler bash
```

## 2. 编译项目

进入容器后执行：

```bash
cd /home/workspace/pony_compiler/src/build
cmake --build . --target Pony -j1
```

如果最后看到：

```text
[100%] Built target Pony
```

说明编译成功。

## 3. 测试冗余 transpose 优化

查看优化前：

```bash
./bin/pony ../../test/test_13.pony -emit=mlir
```

查看优化后：

```bash
./bin/pony ../../test/test_13.pony -emit=mlir -opt
```

优化后的输出里，`transpose(transpose(x))` 会被消掉；三重 transpose 会被化简成一次 transpose。

也可以直接运行：

```bash
./bin/pony ../../test/test_13.pony -emit=jit
```

预期会先输出原矩阵，再输出转置矩阵。

## 4. 测试矩阵转置乘法 @

执行：

```bash
./bin/pony ../../test/test_10.pony -emit=jit
```

预期输出：

```text
14.000000 32.000000
32.000000 77.000000
```

如果要看 lowering 后的 affine MLIR：

```bash
./bin/pony ../../test/test_10.pony -emit=mlir-affine
```
