# 性能分析火焰图

* 下载FlameGraph工程
[root@localhost FlameGraph]# git remote -v
origin	https://github.com/brendangregg/FlameGraph.git (fetch)
origin	https://github.com/brendangregg/FlameGraph.git (push)
* 安装perf
* 如何产生火焰图

  ```
  perf record -F 49 -a -g -- sleep 5
  mv perf.data ../
  perf report
  perf script
  perf script|FlameGraph/stackcollapse-perf.pl |FlameGraph/flamegraph.pl >1.svg
  ```
