# 静态链接库 vs 动态链接库

## 静态链接库
```
// main.c
#include <stdio.h>
#include "vector.h"

int x[2] = {1, 2};
int y[2] = {3, 4};

int z[2];

int main()
{
	addvec(x, y, z, 2);
	printf("z = [%d %d]\n", z[0], z[1]);
	return 0;
}
```

```
源文件 main.c  vector.h

		----------------------
		| 翻译器              |            
		| (cpp, ccc1, as)    |      libvector.a      ibc.a  静态库
		----------------------
		                                              printf.o  和
可重定位目标文件   main.o               addvec.o     printf.o 调用的模块

			-------------------------------------
			| 链接器（ld）                        |
			-------------------------------------
			
			          p   完全连接的可执行目标文件

```

通过以上过程描述，
