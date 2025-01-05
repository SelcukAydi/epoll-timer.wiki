### EpollTimer
```cpp
/**
* @brief Starts the main loop on the timer object. This method should be invoked from dedicated threads.
*
* @note The loop can be broken by breakLoop() method.
*/
void loop();


/**
* @brief Executes one-shot loop till all the timer objects are consumed pending to be expired.
*/
void loopConsumeAll();

/**
* @brief Breaks the main loop.
*/
void breakLoop();
```
### EpollTimerScheduler
```cpp
/**
 * @brief Schedules the desired timer safely with the given constraints.
 *
 * @param time_point The time point at which this timer must timeout.
 * @param callback The callback which is invoked on timeout.
 * @param payload Optional payload to be passed through the callback.
 * @param backoff_timeout_in_ms Controls the behavior of failure. The behavior depends on the following constraints:
 * if backoff_timeout_in_ms is negative then this method tries to schedule the timer and returns the result
 * immediately. if backoff_timeout_in_ms is zero then this method tries to schedule the timer if the status is
 * kTryAgain. Otherwise, it returns failure. if backoff_timeout_in_ms is positive then this method tries to schedule the
 * timer until the backoff timeout point.
 *
 * @return Returns Result object. This object is a pair of TiemrTaskProxy and a status that refers to the schedule
 * was failed or successful.
 *
 * If the schedule is successful then the proxy object is not nullptr. Otherwise, the proxy object is nullptr, and the
 * status refers to the failure.
 */
Result schedule(const TimerTask::TimePoint& time_point, const Callback& callback,
				std::unique_ptr<TimerTaskPayload> payload = nullptr, std::int64_t backoff_timeout_in_ms = 0);


/**
 * @brief Schedules the desired timer safely with the given constraints.
 *
 * @param timeout The desired timeout in seconds that this timer must timeout.
 * @param callback The callback which is invoked on timeout.
 * @param payload Optional payload to be passed through the callback.
 * @param backoff_timeout_in_ms Controls the behavior of failure. The behavior depends on the following constraints:
 * if backoff_timeout_in_ms is negative then this method tries to schedule the timer and returns the result
 * immediately. if backoff_timeout_in_ms is zero then this method tries to schedule the timer if the status is
 * kTryAgain. Otherwise, it returns failure. if backoff_timeout_in_ms is positive then this method tries to schedule the
 * timer until the backoff timeout point.
 *
 * @return Returns Result object. This object is a pair of TiemrTaskProxy and a status that refers to the schedule
 * was failed or successful.
 *
 * If the schedule is successful then the proxy object is not nullptr. Otherwise, the proxy object is nullptr, and the
 * status refers to the failure.
 */
 Result schedule(const std::chrono::seconds& timeout, const Callback& callback,
                    std::unique_ptr<TimerTaskPayload> payload = nullptr, std::int64_t backoff_timeout_in_ms = 0);

/**
 * @brief Schedules the desired timer safely with the given constraints.
 *
 * @param timeout The desired timeout in milliseconds that this timer must timeout.
 * @param callback The callback which is invoked on timeout.
 * @param payload Optional payload to be passed through the callback.
 * @param backoff_timeout_in_ms Controls the behavior of failure. The behavior depends on the following constraints:
 * if backoff_timeout_in_ms is negative then this method tries to schedule the timer and returns the result
 * immediately. if backoff_timeout_in_ms is zero then this method tries to schedule the timer if the status is
 * kTryAgain. Otherwise, it returns failure. if backoff_timeout_in_ms is positive then this method tries to schedule the
 * timer until the backoff timeout point.
 *
 * @return Returns Result object. This object is a pair of TiemrTaskProxy and a status that refers to the schedule
 * was failed or successful.
 *
 * If the schedule is successful then the proxy object is not nullptr. Otherwise, the proxy object is nullptr, and the
 * status refers to the failure.
 */
Result schedule(const std::chrono::milliseconds& timeout, const Callback& callback,
				std::unique_ptr<TimerTaskPayload> payload = nullptr, std::int64_t backoff_timeout_in_ms = 0);
```
### TimerTaskProxy
