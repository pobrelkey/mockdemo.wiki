## Introduction

Performance shouldn't be a major consideration driving one's choice of mocking library; the overhead of a mock object library over any sane number of unit tests is minimal.  Still, having noticed that performance had been raised as an issue in the discussion list of at least one other mocking library, I got curious as to how performance compares among the various mocking libraries available today.  I cobbled together an informal benchmarking suite, results of which are below.


## The Benchmarks

I wrote a simple class, [Benchmocker](https://github.com/pobrelkey/mockdemo/blob/master/src/test/java/mockdemo/Benchmocker.java), that repeatedly runs all the tests in the MockingLibraryComparison example project for each of six mocking libraries.  Rather than run e.g. the Mockito test 1000 times in a row, followed by the EasyMock test, etc., the tests are run in cycles using a randomized order each cycle, to counter any performance gain/loss one mocking library may derive from running immediately after any other.

The test was set to repeatedly execute runs from 1 to 10,000 test cycles.  The cases above 1,000 cycles should be seen as extreme stress tests - most real-world projects I've seen tend to break up their build into several segments that run in parallel before reaching this number of unit test classes over the life of a single JVM.

82 full sets of test runs were obtained (a scheduled reboot occurred in the middle of the 83rd set of runs).  80 of these sets of runs were analyzed - the first set was thrown out to counter possible startup effects (jars getting loaded into file cache etc.), while the last full and partial final sets were thrown out to counter possible increased system load ahead of the scheduled reboot which terminated the run.

Testing was done over a nine-hour period on a 3.33 GHz 12-core Xeon W3680 running Windows XP with 4 GB RAM.  JDK used was Sun JDK 1.6.0_20.  Tests were run serially, i.e. only utilizing one core.  The machine was unattended and had minimal other system load during this time.


## The Results

<table border="1">
<tr>
<th rowspan="2">library</th>
<th colspan="12">average total run times (# test runs)</th>
</tr>
<tr>
<th>1</th>
<th>5</th>
<th>10</th>
<th>25</th>
<th>50</th>
<th>100</th>
<th>250</th>
<th>500</th>
<th>1000</th>
<th>2500</th>
<th>5000</th>
<th>10000</th>
</tr>
<tr>
<td>!EasyMock 3.0</td>
<td align="right">221.08</td>
<td align="right">228.90</td>
<td align="right">246.93</td>
<td align="right">252.00</td>
<td align="right">304.10</td>
<td align="right">369.58</td>
<td align="right">554.38</td>
<td align="right">901.25</td>
<td align="right">1698.15</td>
<td align="right">3854.33</td>
<td align="right">7500.64</td>
<td align="right">14821.36</td>
</tr>
<tr>
<td>JMock 1.2.0</td>
<td align="right">32.40</td>
<td align="right">37.60</td>
<td align="right">43.08</td>
<td align="right">61.95</td>
<td align="right">89.03</td>
<td align="right">135.85</td>
<td align="right">266.60</td>
<td align="right">509.10</td>
<td align="right">1023.55</td>
<td align="right">2638.08</td>
<td align="right">5307.23</td>
<td align="right">10839.00</td>
</tr>
<tr>
<td>JMock 2.5.1</td>
<td align="right">139.08</td>
<td align="right">160.40</td>
<td align="right">159.55</td>
<td align="right">190.85</td>
<td align="right">243.48</td>
<td align="right">311.25</td>
<td align="right">622.18</td>
<td align="right">1129.18</td>
<td align="right">2157.38</td>
<td align="right">5253.56</td>
<td align="right">10466.79</td>
<td align="right">20803.69</td>
</tr>
<tr>
<td>JMockit 0.999.10</td>
<td align="right">64.88</td>
<td align="right">104.05</td>
<td align="right">155.20</td>
<td align="right">303.88</td>
<td align="right">544.25</td>
<td align="right">1214.30</td>
<td align="right">3522.93</td>
<td align="right">7371.78</td>
<td align="right">15586.53</td>
<td align="right">41209.77</td>
<td align="right">84129.59</td>
<td align="right">170785.90</td>
</tr>
<tr>
<td>Mockito 1.8.5</td>
<td align="right">391.00</td>
<td align="right">419.70</td>
<td align="right">490.03</td>
<td align="right">654.28</td>
<td align="right">959.75</td>
<td align="right">1634.15</td>
<td align="right">3896.45</td>
<td align="right">7616.45</td>
<td align="right">15287.98</td>
<td align="right">38894.18</td>
<td align="right">78427.74</td>
<td align="right">158137.74</td>
</tr>
<tr>
<td>Moxie 0.9.1-SNAPSHOT (22 July 2011)</td>
<td align="right">70.25</td>
<td align="right">87.23</td>
<td align="right">99.73</td>
<td align="right">136.35</td>
<td align="right">208.08</td>
<td align="right">345.25</td>
<td align="right">746.78</td>
<td align="right">1433.93</td>
<td align="right">2918.70</td>
<td align="right">7304.69</td>
<td align="right">14661.15</td>
<td align="right">29371.31</td>
</tr>
</table>

<table border="1">
<tr>
<th rowspan="2">library</th>
<th colspan="12">time per test class (# test runs)</th>
</tr>
<tr>
<th>1</th>
<th>5</th>
<th>10</th>
<th>25</th>
<th>50</th>
<th>100</th>
<th>250</th>
<th>500</th>
<th>1000</th>
<th>2500</th>
<th>5000</th>
<th>10000</th>
</tr>
<tr>
<td>!EasyMock 3.0</td>
<td align="right">221.08</td>
<td align="right">45.78</td>
<td align="right">24.69</td>
<td align="right">10.08</td>
<td align="right">6.08</td>
<td align="right">3.70</td>
<td align="right">2.22</td>
<td align="right">1.80</td>
<td align="right">1.70</td>
<td align="right">1.54</td>
<td align="right">1.50</td>
<td align="right">1.48</td>
</tr>
<tr>
<td>JMock 1.2.0</td>
<td align="right">32.40</td>
<td align="right">7.52</td>
<td align="right">4.31</td>
<td align="right">2.48</td>
<td align="right">1.78</td>
<td align="right">1.36</td>
<td align="right">1.07</td>
<td align="right">1.02</td>
<td align="right">1.02</td>
<td align="right">1.06</td>
<td align="right">1.06</td>
<td align="right">1.08</td>
</tr>
<tr>
<td>JMock 2.5.1</td>
<td align="right">139.08</td>
<td align="right">32.08</td>
<td align="right">15.96</td>
<td align="right">7.63</td>
<td align="right">4.87</td>
<td align="right">3.11</td>
<td align="right">2.49</td>
<td align="right">2.26</td>
<td align="right">2.16</td>
<td align="right">2.10</td>
<td align="right">2.09</td>
<td align="right">2.08</td>
</tr>
<tr>
<td>JMockit 0.999.10</td>
<td align="right">64.88</td>
<td align="right">20.81</td>
<td align="right">15.52</td>
<td align="right">12.16</td>
<td align="right">10.89</td>
<td align="right">12.14</td>
<td align="right">14.09</td>
<td align="right">14.74</td>
<td align="right">15.59</td>
<td align="right">16.48</td>
<td align="right">16.83</td>
<td align="right">17.08</td>
</tr>
<tr>
<td>Mockito 1.8.5</td>
<td align="right">391.00</td>
<td align="right">83.94</td>
<td align="right">49.00</td>
<td align="right">26.17</td>
<td align="right">19.20</td>
<td align="right">16.34</td>
<td align="right">15.59</td>
<td align="right">15.23</td>
<td align="right">15.29</td>
<td align="right">15.56</td>
<td align="right">15.69</td>
<td align="right">15.81</td>
</tr>
<tr>
<td>Moxie 0.9.1-SNAPSHOT (22 July 2011)</td>
<td align="right">70.25</td>
<td align="right">17.45</td>
<td align="right">9.97</td>
<td align="right">5.45</td>
<td align="right">4.16</td>
<td align="right">3.45</td>
<td align="right">2.99</td>
<td align="right">2.87</td>
<td align="right">2.92</td>
<td align="right">2.92</td>
<td align="right">2.93</td>
<td align="right">2.94</td>
</tr>
</table>


## Conclusions

Mockito, despite being one of the best regarded of the major mocking libraries, is far and away the slowest, with JMockit following close behind.  JMock 1 is fastest, but is antiquated and should be avoided.  The remaining libraries perform broadly similarly.  (Moxie is the slowest of these, but hasn't been the subject of any serious performance tuning - functionality and simplicity of syntax have been the focus of development to this point.)

That having been said, the difference in run times between fastest JMock 1 and slowest Mockito mocking libaries is at most 14.5 seconds over a large cycle of 1,000 unit test classes - in most real-world builds of that size, this is not enough of a time savings to justify migrating for performance reasons.  Most projects looking to bring down their test run times will want to look at parallelizing their tests as a somewhat quicker win than migrating to a new mocking library - or should invest that time fixing performance bottlenecks in the application itself.

It should be noted that the tests used don't fully exercise the capabilities of the various mocking libraries - in particular the tests only use interface mocks and not concrete-class mocks.  Further investigation into this area of performance is needed.