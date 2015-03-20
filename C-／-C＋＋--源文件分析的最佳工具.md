    之所以fork go-clang,是正好前一阵在为C/C++的源码分析发愁，正好搜到这个，于是改改发现挺好用的。

    简单总结一下几点使用法：
      1.在关心宏定义的，加 TU_DetailedPreprocessingRecord 标志
      2.关心函数的注释，用参数 "-fparse-all-comments"
      3.其它注释不能直接取到，目前想到的方法是用Token来得到
      