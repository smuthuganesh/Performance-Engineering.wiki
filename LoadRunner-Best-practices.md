* S29_This-Project_Chromium_TruClientWeb_12.63_v1.0
* S29_A1_Action_T01_Navigate-Home
* S29_A1_Action_T04_Reload-Home

* Joe Colantonio Founder, TestGuild
* James Pulley

* HP PC - PAL import
* NEL Report to
* Header set Link 
* Header set NEL
* Header set Report-To

### prepare test data
### browser configuration, versions (resolution, cache, cookies, new tab, new window)
### close unwanted applications and process
### Login, Logoff

### Scenarios, Results
### YYYYMMDD_HHMM (leading zero, 24 hour format)
### 20190315_1330_Baseline_1User 
### 20190316_0630_Benchmark_150Users

### Analysis
### YYYYMMDD_HHMM (leading zero, 24 hour format)
### 20190316_0630_Benchmark_150Users_Technical
### 20190316_0630_Benchmark_150Users_Management

### Analysis Templates
### PeopleSoft_Baseline_Summary_01
### Citrix_ Baseline_Summary_01

### Scripts
### S01_<script descriptive name>_<Web HTTP/HTML protocol><C or JavaScript user><12.55 LR release>_<Release, version of the script>
### S01_IBMWatsonApigeeURL_WebC12.55_v1.01

### Transactions
### S01_T01_<Transaction descriptive name> 
### S01_IBM_A01_Login_T001_EnterLoginCredentials


### vuser_init:
### /* -----------------------------------
###         Script Filename: 
###         Description:
###         Author:
###         Creation Date:
###         Revision History:
### -------------------------------------- */
### /* -----------------------------------
###         Custom Functions:
###         Variables:
###         Transaction:
### -------------------------------------- */

### Parameters:
### s_ system derived, such as dates
### c_ correlation
### d_ derived by developing custom code or uses
### p_ parameter (file or other built in LR type)

### Javascript variables
### str_camelNotation

### Think Time:
### use outside transactions after every transaction (suggested 5 seconds)

### Checklist:
### 1. Replay -> Runtime Settings -> General -> Miscellaneouse -> Automatic Transactions -> Define each action as a transaction (disable it)
### 2. Replay -> Runtime Settings -> General -> Log -> Detail Level -> Extended Log (disable it)
### 3. Replay -> Runtime Settings -> General -> Run Logic -> Number of iterations (set 1, for debugging purpose set > 1)
### 4. Replay -> Runtime Settings -> General -> Log -> Log Options -> Send messages -> Log when error occurs and limit log cache to (set 100 KB)
### 5. Record -> Recording Options -> General -> Script -> Generate think time greater than threshold (disable it)