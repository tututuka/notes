# 数据中异常值校验的几种方法

## IQR法
- IQR法，即四分位距法，是一种用于识别异常值的统计技术。它基于数据的分位数，特别是第一四分位数（Q1）和第三四分位数（Q3），以及它们之间的距离（即四分位距，IQR）。IQR是描述统计学中衡量数据分散程度的一个方法，它表示在不考虑数据极端值的情况下，数据集中中间50%的数据的范围。

### 四分位距（IQR）的计算步骤

- 将数据集按照数值大小排序。
- 计算第一四分位数（Q1），即数据集中25%的数据点的小值。
- 计算第三四分位数（Q3），即数据集中75%的数据点的小值。
- 计算IQR：( IQR = Q3 - Q1 )。
- 识别异常值：
	- 一旦有了IQR，就可以设定异常值的阈值，通常使用以下规则：

	- 低于 ( Q1 - 1.5 * IQR ) 或高于 ( Q3 + 1.5 * IQR ) 的数据点被认为是异常值。
	- 这个1.5的系数是一个常用的选择，但有时也会根据具体情况使用不同的系数，例如1.0或3.0。

### 算法优缺点
#### IQR法的优点：
- 不受极端值的影响，因为它使用的是分位数而不是平均值。
容易理解和计算。

- 对于不对称数据分布，它通常比基于标准差的方法更有效。

#### IQR法的缺点：
- 对于具有重尾分布的数据，可能会将实际的正常值误判为异常值。
- 在数据集非常小的情况下，四分位数可能会受到少数数据点的强烈影响。

### 应用示例：

- 假设有一个数据集 [12, 15, 18, 20, 22, 25, 27, 100]：

- 排序后的数据集：[12, 15, 18, 20, 22, 25, 27, 100]。
- ( Q1 = 18 )（数据集中第50%的数据点小值）。
- ( Q3 = 25 )（数据集中第75%的数据点小值）。
- ( IQR = Q3 - Q1 = 25 - 18 = 7 )。
- 异常值阈值：( Q1 - 1.5 * IQR = 18 - 1.5 * 7 = 5.5 ) 和 ( Q3 + 1.5 * IQR = 25 + 1.5 * 7 = 38.5 )。
- 根据阈值，数据集中的100将被识别为异常值。
- IQR法是一种非常实用的工具，可以帮助我们在数据清洗过程中识别和处理异常值。

### python代码

```python
#!/bin/env python
# -*- coding: utf-8 -*-

# Anomaly direction enum
class AnomalyDirection:
	"""Anomaly direction enum class"""
	NORMAL = 0      # Normal / no anomaly
	INCREASE = 1    # Anomaly: rate increased
	DECREASE = -1   # Anomaly: rate decreased

def calculate_percentile(data, percentile):
	"""
	Calculate the percentile value of a dataset.
	Args:
		data: list of numeric values
		percentile: target percentile (0-100)
	Returns:
		percentile value as float
	"""
	if not data:
		return 0.0
	
	# Sort the data
	sorted_data = sorted(data)
	n = len(sorted_data)
	
	if n == 1:
		return float(sorted_data[0])
	
	# Compute the fractional index using linear interpolation (R-6 quantile method)
	index = (percentile / 100.0) * (n - 1)
	
	if index == int(index):
		# Index is an integer, return the exact value
		return float(sorted_data[int(index)])
	else:
		# Linear interpolation between adjacent values
		lower_index = int(index)
		upper_index = lower_index + 1
		weight = index - lower_index
		
		if upper_index >= n:
			return float(sorted_data[-1])
		
		lower_value = sorted_data[lower_index]
		upper_value = sorted_data[upper_index]
		
		return lower_value + weight * (upper_value - lower_value)

def iqr_anomaly_detection_pure(rates, check_value):
	"""
	Pure Python IQR (Interquartile Range) anomaly detection algorithm.
	No dependency on numpy or any third-party library.

	Args:
		rates - list or tuple of timeout rate values
	Returns:
		direction - whether the latest point is anomalous and its direction
		direction: AnomalyDirection enum value
	"""
	# Require at least 4 data points to compute quartiles
	if len(rates) < 4:
		return AnomalyDirection.NORMAL
	
	# Convert to list for compatibility
	rates_list = list(rates)
	
	# Compute Q1 (25th percentile)
	q1 = calculate_percentile(rates_list, 25.0)
	
	# Compute Q3 (75th percentile)
	q3 = calculate_percentile(rates_list, 75.0)
	
	# Compute IQR
	iqr = q3 - q1
	
	# Compute anomaly bounds: Q1 - 1.5*IQR  and  Q3 + 1.5*IQR
	lower_bound = q1 - 1.5 * iqr
	upper_bound = q3 + 1.5 * iqr

	if check_value > upper_bound:
		return AnomalyDirection.INCREASE  # anomaly: increased
	elif check_value < lower_bound:
		return AnomalyDirection.DECREASE  # anomaly: decreased
	else:
		return AnomalyDirection.NORMAL   # normal

# region ------------------ test_case ------------------
def print_debug_info(values, check_value, name="dataset"):
	"""
	Print debug information for an IQR analysis run.
	"""
	if len(values) < 4:
		print "%s: not enough data (at least 4 points required)" % name
		return
	
	values_list = list(values)
	q1 = calculate_percentile(values_list, 25.0)
	q3 = calculate_percentile(values_list, 75.0)
	iqr = q3 - q1
	lower_bound = q1 - 1.5 * iqr
	upper_bound = q3 + 1.5 * iqr
	latest_rate = values_list[-1]

	print "=== %s IQR Analysis ===" % name
	print "Data:                   %s" % values_list
	print "check_value:            %s" % check_value
	print "Q1 (25th percentile):   %.6f" % q1
	print "Q3 (75th percentile):   %.6f" % q3
	print "IQR (Q3 - Q1):          %.6f" % iqr
	print "Lower bound (Q1-1.5*IQR): %.6f" % lower_bound
	print "Upper bound (Q3+1.5*IQR): %.6f" % upper_bound
	print "Latest value:           %.6f" % latest_rate
	
	direction = iqr_anomaly_detection_pure(values, check_value)
	if direction == AnomalyDirection.INCREASE:
		print "Result: ANOMALY - increased"
	elif direction == AnomalyDirection.DECREASE:
		print "Result: ANOMALY - decreased"
	else:
		print "Result: NORMAL"
	print ""

def run_tests():
	"""
	Run all IQR anomaly detection test cases.
	"""
	print "Running IQR anomaly detection test cases..."
	print ""
	
	# Test 1: normal data - no anomaly
	test_case_1 = [0.001, 0.002, 0.0015, 0.0018, 0.0022, 0.0019]
	print_debug_info(test_case_1, 1, "Test1-Normal")
	
	# Test 2: anomaly increased - last value is significantly higher
	test_case_2 = [0.001, 0.002, 0.0015, 0.0018, 0.0022, 0.015]
	print_debug_info(test_case_2, 1, "Test2-AnomalyIncreased")
	
	# Test 3: anomaly decreased - last value is significantly lower
	test_case_3 = [0.005, 0.006, 0.0055, 0.0058, 0.0062, 0.0001]
	print_debug_info(test_case_3, 1, "Test3-AnomalyDecreased")
	
	# Test 4: insufficient data - fewer than 4 points
	test_case_4 = [0.001, 0.002, 0.0015]
	print_debug_info(test_case_4, 1, "Test4-InsufficientData")
	
	# Test 5: all values identical
	test_case_5 = [0.002, 0.002, 0.002, 0.002, 0.002]
	print_debug_info(test_case_5, 0.002, "Test5-AllSameValues")
	
	# Test 6: integer sequence
	test_case_6 = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
	print_debug_info(test_case_6, 1, "Test6-IntegerSequence")
	
	# Test 7: real-world timeout rate data
	test_case_7 = [0.001973, 0.001962, 0.001845, 0.001901, 0.002156, 0.001834, 0.002012]
	print_debug_info(test_case_7, 1, "Test7-RealTimeoutRates")
	
	# Test 8: mild anomaly - last value slightly above threshold
	test_case_8 = [0.001, 0.0012, 0.0009, 0.0011, 0.0013, 0.0035]
	print_debug_info(test_case_8, 1, "Test8-MildAnomalyIncreased")

# endregion ------------------ test_case ------------------

if __name__ == "__main__":
	run_tests()
	print "All tests completed!"

```

## Z-Score法

- Z-Score方法是一种在统计学中常用的技术，用于识别数据集中的异常值。这种方法基于一个简单的原理：在一个正态分布的数据集中，大部分数据应该紧密地围绕在均值附近，并且大约68%的数据应该落在均值的一个标准差范围内，约95%的数据落在两个标准差范围内，而几乎全部（99.7%）的数据应该在三个标准差范围内。因此，超出这个范围的数据点可以被视为潜在的异常值。

### Z-Score的计算公式
- Z = (X - mu) / sigma
- 其中：
	- ( X ) 是单个原始数据值。
	- ( mu ) 是总体均值。
	- ( sigma ) 是总体标准差。

- 使用Z-Score识别异常值的步骤：
	- 计算数据集的均值（ mu ）和标准差（ sigma ）。
	- 对于数据集中的每个数据点，计算其Z-Score。
	- 确定阈值，常用的阈值是3（即数据点的Z-Score小于-3或大于3则被认为是异常值）。

### 优点和缺点
#### Z-Score方法的优点：

- 简单易行，容易理解和计算。
- 对于正态分布的数据，Z-Score提供了一种直观的方式来识别异常值。
#### Z-Score方法的缺点：

- 它假设数据是正态分布的，对于非正态分布的数据，Z-Score可能不够有效。

- 在小样本数据集中，由于样本均值和标准差可能不准确地估计总体参数，Z-Score可能不准确。

- 它不能提供异常值产生的原因，可能需要进一步的分析来确定异常值是否由错误或其他重要因素造成。

- 在实际应用中，Z-Score方法通常与其他方法（如IQR法）结合使用，以提高异常值检测的准确性和可靠性。在处理异常值时，应谨慎行事，因为有时候异常值可能代表了重要的信息。

### python代码
```python
#!/bin/env python
# -*- coding: utf-8 -*-

class AnomalyDirection:
	NORMAL = 0      # Normal / no anomaly
	INCREASE = 1    # Anomaly: rate increased
	DECREASE = -1   # Anomaly: rate decreased


def _mean(data):
	return sum(data) / float(len(data))


def _std(data):

	m = _mean(data)
	variance = sum((x - m) ** 2 for x in data) / float(len(data))
	return variance ** 0.5


def moving_zscore_anomaly_detection_pure(rates, check_value):
	if len(rates) < 2:
		return False, AnomalyDirection.NORMAL

	values_list = list(rates)

	if len(values_list) == 0:
		return False, AnomalyDirection.NORMAL

	window_mean = _mean(values_list)
	window_std  = _std(values_list)

	if window_std == 0:
		return False, AnomalyDirection.NORMAL

	z_score = (check_value - window_mean) / window_std

	if z_score > 2.5:
		return AnomalyDirection.INCREASE   # anomaly: increased
	elif z_score < -2.5:
		return AnomalyDirection.DECREASE   # anomaly: decreased
	else:
		return AnomalyDirection.NORMAL    # normal

def _direction_label(direction):
	if direction == AnomalyDirection.INCREASE:
		return "ANOMALY - increased"
	elif direction == AnomalyDirection.DECREASE:
		return "ANOMALY - decreased"
	else:
		return "NORMAL"


if __name__ == "__main__":

	# ------------------------------------------------------------------
	# Test 1: normal data - latest value well within historical range
	# Expected: NORMAL
	# ------------------------------------------------------------------
	data1 = [0.001, 0.0012, 0.0011, 0.0013, 0.0010, 0.0012]
	check_value1 = 0.0011
	direction1 = moving_zscore_anomaly_detection_pure(data1, check_value1)
	print "Test 1 - Normal data"
	print "  Data:         %s" % data1
	print "  CheckValue:   %s" % check_value1
	print "  Result:       %s" % _direction_label(direction1)
	print ""

	# ------------------------------------------------------------------
	# Test 2: anomaly increased - latest value is a large spike
	# Expected: ANOMALY - increased
	# ------------------------------------------------------------------
	data2 = [0.001, 0.0012, 0.0011, 0.0013, 0.0010, 0.0012]
	check_value2 = 0.020
	direction2 = moving_zscore_anomaly_detection_pure(data2, check_value2)
	print "Test 2 - Anomaly increased (spike)"
	print "  Data:         %s" % data2
	print "  CheckValue:   %s" % check_value2
	print "  Result:       %s" % _direction_label(direction2)
	print ""

	# ------------------------------------------------------------------
	# Test 3: anomaly decreased - latest value drops far below baseline
	# Expected: ANOMALY - decreased
	# ------------------------------------------------------------------
	data3 = [0.008, 0.0082, 0.0079, 0.0081, 0.0080, 0.0083]
	check_value3 = 0.0001
	direction3 = moving_zscore_anomaly_detection_pure(data3, check_value3)
	print "Test 3 - Anomaly decreased (drop)"
	print "  Data:         %s" % data3
	print "  CheckValue:   %s" % check_value3
	print "  Result:       %s" % _direction_label(direction3)
	print ""
```

## EWMA控制图


```python
#!/bin/env python
# -*- coding: utf-8 -*-

# Anomaly direction enum
class AnomalyDirection:
	"""Anomaly direction enum class"""
	NORMAL = 0      # Normal / no anomaly
	INCREASE = 1    # Anomaly: trend increased
	DECREASE = -1   # Anomaly: trend decreased

def _mean(data):
	return sum(data) / float(len(data))

def _std(data):
	m = _mean(data)
	variance = sum((x - m) ** 2 for x in data) / float(len(data))
	return variance ** 0.5

def trend_anomaly_detection_pure(rates, trend_window=7):
	# Require at least 2x the window size to have a meaningful historical baseline
	if len(rates) < trend_window * 2:
		return AnomalyDirection.NORMAL

	rates_list = list(rates)

	# Recent window: last N values
	recent_data = rates_list[-trend_window:]

	# Historical baseline: everything before the recent window
	historical_data = rates_list[:-trend_window]

	recent_mean = _mean(recent_data)
	historical_mean = _mean(historical_data)
	historical_std = _std(historical_data)

	# Guard against zero standard deviation (flat historical data)
	if historical_std == 0:
		return AnomalyDirection.NORMAL

	# Z-score of the recent mean relative to the historical baseline
	trend_z_score = (recent_mean - historical_mean) / historical_std

	# Threshold: |Z| > 2.0 is considered a trend anomaly
	if trend_z_score > 2.0:
		return AnomalyDirection.INCREASE
	elif trend_z_score < -2.0:
		return AnomalyDirection.DECREASE
	else:
		return AnomalyDirection.NORMAL

def _direction_label(direction):
	"""Return a human-readable label for an AnomalyDirection value."""
	if direction == AnomalyDirection.INCREASE:
		return "ANOMALY - trend increased"
	elif direction == AnomalyDirection.DECREASE:
		return "ANOMALY - trend decreased"
	else:
		return "NORMAL"

def _run_test(name, rates, trend_window=7, expected_direction=None):
	"""
	Run a single test case and print the result.
	Args:
		name               - descriptive name for the test
		rates              - input data list
		trend_window       - trend window size
		expected_direction - expected AnomalyDirection value (optional assertion)
	"""
	direction = trend_anomaly_detection_pure(rates, trend_window)

	status = "PASS"
	if expected_direction is not None and direction != expected_direction:
		status = "FAIL (expected %d, got %d)" % (expected_direction, direction)

	print "[%s] %s" % (status, name)
	print "  data(%d pts): %s" % (len(rates), rates)
	print "  trend_window: %d" % trend_window
	print "  result: %s" % _direction_label(direction)
	print ""

if __name__ == "__main__":
	print "Running trend anomaly detection test cases..."
	print ""

	# ------------------------------------------------------------------
	# Test 1: Clear upward trend in the last 7 days
	#   Historical baseline (~0.002), recent window spikes to ~0.008
	#   Expected: INCREASE
	# ------------------------------------------------------------------
	historical = [0.002, 0.0021, 0.0019, 0.0022, 0.002, 0.0021, 0.0018,
	              0.002, 0.0019, 0.0021]
	recent     = [0.008, 0.0085, 0.009, 0.0082, 0.0088, 0.0091, 0.0087]
	_run_test(
		name="Upward trend - recent window clearly above baseline",
		rates=historical + recent,
		trend_window=7,
		expected_direction=AnomalyDirection.INCREASE
	)

	# ------------------------------------------------------------------
	# Test 2: Clear downward trend in the last 7 days
	#   Historical baseline (~0.005), recent window drops to ~0.001
	#   Expected: DECREASE
	# ------------------------------------------------------------------
	historical2 = [0.005, 0.0051, 0.0049, 0.005, 0.0052, 0.0048, 0.005,
	               0.0051, 0.0049, 0.005]
	recent2     = [0.001, 0.0011, 0.0009, 0.001, 0.0012, 0.001, 0.0011]
	_run_test(
		name="Downward trend - recent window clearly below baseline",
		rates=historical2 + recent2,
		trend_window=7,
		expected_direction=AnomalyDirection.DECREASE
	)

	# ------------------------------------------------------------------
	# Test 3: No significant trend - recent window stays close to baseline
	#   Expected: NORMAL
	# ------------------------------------------------------------------
	stable = [0.002, 0.0021, 0.0019, 0.0022, 0.002,
	          0.0021, 0.0018, 0.002, 0.0019, 0.0021,
	          0.002, 0.0020, 0.0021, 0.0019, 0.002,
	          0.0021, 0.002, 0.0019]
	_run_test(
		name="Stable data - no trend anomaly",
		rates=stable,
		trend_window=7,
		expected_direction=AnomalyDirection.NORMAL
	)

	print "All tests completed!"

```