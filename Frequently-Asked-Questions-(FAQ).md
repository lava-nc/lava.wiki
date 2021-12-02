# Install
* **Why are unit tests failing with the error `OSError: [Errno 24] Too many open files`?** <br>
  Lava multiprocessing is trying to open too many file handles and linux is configured to allow less than the file handles lava is trying to open. This can be worked around by setting the number of open file limits or 'ulimit' higher: `ulimit -n 4096`
# Processes
* **Why does does my code deadlock/ hang/ wait indefinitely?** <br>
  One possible reason for this could be that you use a system of processes where at least one of the processes is still waiting for a signal at its input port thus blocking downstream activity. This is a common issue while designing recurrent processes. For further understanding/clarification on this problem please refer to https://github.com/lava-nc/lava/issues/32 and https://github.com/lava-nc/lava/issues/100