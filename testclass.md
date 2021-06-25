@DataProvider(parallel = false, name = "inputData")
    Object[][] createInputTestData(Method method) {
        Object[][] soapMessage = null
        String namespaceUri = null;
        try {
            String sheetName = ConfigProperties.getProp(method.getName() + "_data").toString();
            int i = 0
            Integer valueRowIndex = 0;
            if(sheetName.contains(",")){
                String[] config = ConfigProperties.getProp(method.getName() + "_data").toString().split(",")
                sheetName = config[0]
                namespaceUri = config[1]
            }
            HashMap<Integer, List<String>> req_sheet = excelHelper.getSheetInfo(sheetName)
            System.out.println(sheetName + " :: No. of rows in sheet = " + req_sheet.size())
            if (method.getName().equalsIgnoreCase("IAM_getAppInfo_Test")) {
                if(namespaceUri!=null) {
                    valueRowIndex = i + 1
                    soapMessage = new Object[1][2]
                    CopyOnWriteArrayList<String> rowData = new CopyOnWriteArrayList(req_sheet.get(valueRowIndex))
                    //Get Test case Id
                    soapMessage[i][0] = rowData.get(rowData.size() - 2)
                    //Add dynamically formed request xml to list
                    rowData.add(soapBuilder.excelToSOAPXml(sheetName,namespaceUri))
                    soapMessage[i][1] = rowData
                }
            } else if(namespaceUri!=null){
                soapMessage = new Object[req_sheet.size() - 1][2]
                while (i < (req_sheet.size() - 1)) {
                    valueRowIndex = i + 1;
                    CopyOnWriteArrayList<String> rowData = new CopyOnWriteArrayList(req_sheet.get(valueRowIndex))
                    //get Test Case Id
                    soapMessage[i][0] = rowData.get(rowData.size() - 2)
                    //Add dynamically formed request xml to list
                    rowData.add(soapBuilder.excelToSOAPXml(req_sheet, valueRowIndex, sheetName,8,namespaceUri))
                    soapMessage[i][1] = rowData
                    i = i + 1
                }
            }
        } catch (Throwable te) {
            te.printStackTrace()
            ExtentTestManager.getTest().log(LogStatus.ERROR, "Exception occured while running data provider...!", te)
        }
        return soapMessage
    }

    @Test(groups = [TestGroups.SMOKE_TEST, TestGroups.REGRESSION_TEST] , dataProvider = "inputData", priority = 0, enabled = true)
    public void IAM_getAppInfo_Test(String testCaseId, List<String> reqRowData) {
        WHEN("getAppInfo request")
        AND("Prepare request xml")
        AND("POST web service request")
        THEN("Response should contains 200 success and validate Success/Error response")

        String endpoint = ConfigProperties.getProp("iamsvcs_endpoint").toString()
        runRequest(endpoint,testCaseId, reqRowData, "", "", "")
    }