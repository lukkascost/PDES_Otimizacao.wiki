PS D:\Repository\PDES_Otimizacao> python -m timeit -n 10 -r 20  -v -c -s "from EXEC_MONO import glcm;" "glcm(10)"
raw times: 26.5 27.1 26.3 26 26.3 26.2 26.3 26.5 26.1 26.2 26.4 26.6 26.1 26.2 26.3 26.6 26.2 26.2 26.3 26
10 loops, best of 20: 2.6 sec per loop
PS D:\Repository\PDES_Otimizacao> python -m timeit -n 10 -r 20  -v -c -s "from EXEC_MONO import glcm;" "glcm(9)"
raw times: 25.9 25.8 26.1 25.8 26.2 26.5 26.3 26 26.3 26.4 26.3 25.9 26.1 25.8 25.8 25.9 26.1 26.1 26.3 26.2
10 loops, best of 20: 2.58 sec per loop
PS D:\Repository\PDES_Otimizacao> python -m timeit -n 10 -r 20  -v -c -s "from EXEC_MONO import glcm;" "glcm(8)"
raw times: 26.3 26.3 26.4 26.3 26.4 26.4 26.6 26.2 26.4 26.3 26.9 26.5 26.7 26.2 26.2 26.2 26.6 26.3 26.5 26.5
10 loops, best of 20: 2.62 sec per loop
PS D:\Repository\PDES_Otimizacao> python -m timeit -n 10 -r 20  -v -c -s "from EXEC_MONO import glcm;" "glcm(7)"
raw times: 26.5 26.7 26.8 26.8 27.2 26.7 26.8 26.8 26.5 27 26.8 26.7 26.6 27 26.7 26.8 26.9 26.8 26.8 27
10 loops, best of 20: 2.65 sec per loop
PS D:\Repository\PDES_Otimizacao> python -m timeit -n 10 -r 20  -v -c -s "from EXEC_MONO import glcm;" "glcm(6)"
raw times: 25 25 25.1 25 25.1 24.9 25 24.9 25 25.3 25 25.2 25.1 24.9 24.9 25.1 24.9 25 24.9 24.8
10 loops, best of 20: 2.48 sec per loop
PS D:\Repository\PDES_Otimizacao> python -m timeit -n 10 -r 20  -v -c -s "from EXEC_MONO import glcm;" "glcm(5)"
raw times: 27.9 27.8 27.8 27.9 27.8 27.9 27.9 27.9 27.9 27.8 27.8 27.8 27.8 27.9 28.1 27.6 27.8 27.8 28 27.8
10 loops, best of 20: 2.76 sec per loop
PS D:\Repository\PDES_Otimizacao> python -m timeit -n 10 -r 20  -v -c -s "from EXEC_MONO import glcm;" "glcm(4)"
raw times: 32.3 32.1 32.2 32.1 32.1 32.3 32.7 32.2 32.3 32.1 32.2 32.3 32.3 32.1 32.3 32.5 32.1 32.1 32.4 32.3
10 loops, best of 20: 3.21 sec per loop
PS D:\Repository\PDES_Otimizacao> python -m timeit -n 10 -r 20  -v -c -s "from EXEC_MONO import glcm;" "glcm(3)"