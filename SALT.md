String excelToSOAPXml(String sheetName) throws SOAPException, IOException {
        SOAPMessage soapRequest = prepareSOAPXml(sheetName)
        ByteArrayOutputStream stream = new ByteArrayOutputStream()
        soapRequest.writeTo(stream)
        String message = new String(stream.toByteArray(), "utf-8")
        return message
    }
    /**
     * This method helps in preparing SOAP request xml by using sheetname as root body element
     * @param sheetName To prepare soap xml with rootBodyElement as sheet name
     * @return string request xml
     */
    String excelToSOAPXml(String sheetName,String namespaceUri) throws SOAPException, IOException {
        SOAPMessage soapRequest = prepareSOAPXml(sheetName,namespaceUri)
        ByteArrayOutputStream stream = new ByteArrayOutputStream()
        soapRequest.writeTo(stream)
        String message = new String(stream.toByteArray(), "utf-8")
        return message
    }
    /**
     * This method prepares String soap xml by reading supplied Excel sheet, sheet name and sheet row number
     * @param req_sheet ,valueRowIndex,sheetName{HashMap object which contains TestData, Excel row number, Excel sheet name}* @return string request xml
     */
    String excelToSOAPXml(HashMap<Integer, List<String>> req_sheet, int valueRowIndex, String sheetName, int nonReqColsCount) throws IOException, SOAPException {
        try {
            List<String> colData = req_sheet.get(valueRowIndex)
            String userReqFromExcel = colData.get(colData.size() - 1)
            if (userReqFromExcel != null && userReqFromExcel.equalsIgnoreCase("Yes")) {
                System.out.println("userReqFromExcel-" + userReqFromExcel)
                return colData.get(colData.size() - 3)
            }
            Map<String, Object> map = new LinkedHashMap<String, Object>()
            extarctDatafromExcel(req_sheet, valueRowIndex, map, nonReqColsCount)
            SOAPMessage soapMessage = prepareSOAPXml(req_sheet, map, sheetName)
            //convert soap xml to string object
            ByteArrayOutputStream stream = new ByteArrayOutputStream()
            soapMessage.writeTo(stream)
            String soapRequest = new String(stream.toByteArray(), "utf-8")
            return soapRequest
        } catch (Throwable te) {
            te.printStackTrace()
            ExtentTestManager.getTest().log(LogStatus.ERROR, "exception occured in invoke_WebService_post method.", te)
        }
    }
    /**
     * This method helps in preparing SOAP request xml by using sheetname as root body element
     * @param sheetName To prepare soap xml with rootBodyElement as sheet name
     * @return string request xml
     */
    SOAPMessage prepareSOAPXml(String rootElement) {
        SOAPMessage soapMessage = null
        try {
            MessageFactory messageFactory = MessageFactory.newInstance(SOAPConstants.SOAP_1_1_PROTOCOL)
            soapMessage = messageFactory.createMessage()
            SOAPPart soapPart = soapMessage.getSOAPPart()
            SOAPEnvelope soapEnvelope = soapPart.getEnvelope()
            soapEnvelope.addNamespaceDeclaration("env", "http://schemas.xmlsoap.org/soap/envelope/")
            soapEnvelope.addNamespaceDeclaration("xs", "http://www.w3.org/2001/XMLSchema")
            soapEnvelope.addNamespaceDeclaration("ns", "http://xmlns.qualcomm.com/it/iv/schemas/1.0.0")
            soapEnvelope.addNamespaceDeclaration("ext", "http://qualcomm.com/services/tibco/iv/requests/ext")
            soapEnvelope.addNamespaceDeclaration("ups", "http://qualcomm.com/services/tibco/iv/upsertrequestext")
            SOAPHeader header = soapEnvelope.getHeader()
            SOAPElement securityElem = header.addChildElement("Security", "wsse", "http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd")
            securityElem.addChildElement("Username", "wsse").setTextContent("hr2iam_svc")
            securityElem.addChildElement("Password", "wsse").setTextContent("W3Ar3N3w1")
            if (header == null) {
                header = soapEnvelope.addHeader()
            }
            /*SOAPPart sp = soapMessage.getSOAPPart();
            SOAPEnvelope se = sp.getEnvelope();*/
            SOAPPart soapPart2 = soapMessage.getSOAPPart()
            SOAPEnvelope envelope = soapPart2.getEnvelope()
            SOAPBody soapBody = envelope.getBody()
            SOAPElement rBodyElement
            if (rootElement.contains("_")) {
                String[] arr = rootElement.split("_")
                rBodyElement = soapBody.addChildElement(arr[1], arr[0])
            } else {
                rBodyElement = soapBody.addChildElement(rootElement, "ns")
            }
            soapMessage.saveChanges()
        }catch(Throwable te){
            te.printStackTrace()
            ExtentTestManager.getTest().log(LogStatus.ERROR, "Exception occured while creating soap request...!", te)
        }
        return soapMessage
    }
    /**
     * This method helps in preparing SOAP request xml by using sheetname as root body element
     * @param sheetName To prepare soap xml with rootBodyElement as sheet name
     * @return string request xml
     */
    SOAPMessage prepareSOAPXml(String rootElement,String namespaceUri) {
        SOAPMessage soapMessage = null
        try{
            MessageFactory messageFactory = MessageFactory.newInstance(SOAPConstants.SOAP_1_1_PROTOCOL)
            SOAPFactory factory = SOAPFactory.newInstance()
            soapMessage = messageFactory.createMessage()
            SOAPPart soapPart = soapMessage.getSOAPPart()
            SOAPEnvelope soapEnvelope = soapPart.getEnvelope()
            soapEnvelope.addNamespaceDeclaration("env", "http://schemas.xmlsoap.org/soap/envelope/")
            soapEnvelope.addNamespaceDeclaration("xs", "http://www.w3.org/2001/XMLSchema")

            SOAPHeader header = soapEnvelope.getHeader()
            SOAPElement securityElem = header.addChildElement("Security", "wsse", "http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd")
            SOAPElement usernameTokenElem = securityElem.addChildElement("UsernameToken", "wsse").addAttribute(soapEnvelope.createName("Id", "wsu", "http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-utility-1.0.xsd"), "UsernameToken-1851883569")
            SOAPElement usernameElem = usernameTokenElem.addChildElement("Username", "wsse")
            //usernameElem.setTextContent("iwsstg_itko")
            usernameElem.setTextContent("hr2iam_svc")
            SOAPElement passwordElem = usernameTokenElem.addChildElement("Password", "wsse")
            passwordElem.setAttribute("Type", "http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-username-token-profile-1.0#PasswordText")
            passwordElem.setTextContent(ConfigProperties.getDecryptedProperty("password2","kWUAB/IWYATkW+KCUaVx4Xs+RFTu6Vzr"))
            if (header == null) {
                header = soapEnvelope.addHeader()
            }
            SOAPPart sp = soapMessage.getSOAPPart()
            SOAPEnvelope se = sp.getEnvelope()
            SOAPPart soapPart2 = soapMessage.getSOAPPart()

            // SOAP Envelope
            SOAPEnvelope envelope = soapPart2.getEnvelope()
            SOAPBody soapBody = envelope.getBody()
            SOAPElement rBodyElement

            rBodyElement = soapBody.addChildElement(rootElement, "",namespaceUri)
            soapMessage.saveChanges()
        }catch(Throwable te){
            te.printStackTrace()
            ExtentTestManager.getTest().log(LogStatus.ERROR, "Exception occured while creating soap request...!", te)
        }
        return soapMessage
    }
    /**
     * To prepare SOAPMessage object by using req_sheet,excelDataMap objects which contains TestData as (Key,Value) which will be prepared as SOAP child element & its value as textnode
     * @param{req_sheet,excelDataMap,rootBodyElement}{Whichwill be used to prepare Xml tags using rootBodyElement with all required namespaces}* @return SOAPMessage request xml
     */
    SOAPMessage prepareSOAPXml(HashMap<Integer, List<String>> req_sheet, Map<String, Object> excelDataMap, String rootBodyElement){
        SOAPMessage soapMessage = null
        try {
            MessageFactory messageFactory = MessageFactory.newInstance(SOAPConstants.SOAP_1_1_PROTOCOL)
            //SOAPFactory factory = SOAPFactory.newInstance();
            soapMessage = messageFactory.createMessage()
            SOAPPart soapPart = soapMessage.getSOAPPart()
            SOAPEnvelope soapEnvelope = soapPart.getEnvelope()
            soapEnvelope.addNamespaceDeclaration("env", "http://schemas.xmlsoap.org/soap/envelope/")
            soapEnvelope.addNamespaceDeclaration("xs", "http://www.w3.org/2001/XMLSchema")
            soapEnvelope.addNamespaceDeclaration("ns", "http://xmlns.qualcomm.com/it/iv/schemas/1.0.0")
            soapEnvelope.addNamespaceDeclaration("ext", "http://qualcomm.com/services/tibco/iv/requests/ext")
            soapEnvelope.addNamespaceDeclaration("ups", "http://qualcomm.com/services/tibco/iv/upsertrequestext")
            soapEnvelope.addNamespaceDeclaration("req", "http://qualcomm.com/ifa/services/ivsvcs/requests")
            soapEnvelope.addNamespaceDeclaration("iam_ns", "http://webservices.qualcomm.com/IAMService/schema/2014-11-12")
            SOAPHeader header = soapEnvelope.getHeader()
            SOAPElement securityElem = header.addChildElement("Security", "wsse", "http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd")
            securityElem.addChildElement("Username", "wsse").setTextContent("hr2iam_svc")
            securityElem.addChildElement("Password", "wsse").setTextContent("W3Ar3N3w1")
            if (header == null) {
                header = soapEnvelope.addHeader()
            }
            /* SOAPPart sp = soapMessage.getSOAPPart();
             SOAPEnvelope se = sp.getEnvelope();*/
            SOAPPart soapPart2 = soapMessage.getSOAPPart()
            SOAPEnvelope envelope = soapPart2.getEnvelope()
            SOAPBody soapBody = envelope.getBody()
            SOAPElement rBodyElement
            if (rootBodyElement.contains("_")) {
                String[] arr = rootBodyElement.split("_")
                rBodyElement = soapBody.addChildElement(arr[1], arr[0])
            } else {
                rBodyElement = soapBody.addChildElement(rootBodyElement, "ns")
            }
            for (Map.Entry<String, Object> entry : excelDataMap.entrySet()) {
                prepareTags(req_sheet, rBodyElement, entry, soapMessage)
            }
            soapMessage.saveChanges()
        } catch (Throwable te) {
            te.printStackTrace()
            ExtentTestManager.getTest().log(LogStatus.ERROR, "Exception occured while creating soap request...!", te)
        }
        return soapMessage
    }
    /**
     * This method prepares String soap xml by reading supplied Excel sheet, sheet name and sheet row number
     * @param req_sheet,valueRowIndex,sheetName {HashMap object which contains TestData, Excel row number, Excel sheet name}
     * @return string request xml
     */
    public String excelToSOAPXml(HashMap<Integer, List<String>> req_sheet, int valueRowIndex, String sheetName,int nonReqColsCount,String namespaceUri) throws IOException, SOAPException {
        try {
            List<String> colData = req_sheet.get(valueRowIndex)
            String userReqFromExcel = colData.get(colData.size() - 1)
            if (userReqFromExcel != null && userReqFromExcel.equalsIgnoreCase("Yes")) {
                System.out.println("userReqFromExcel-" + userReqFromExcel)
                return colData.get(colData.size() - 3)
            }
            Map<String, Object> map = new LinkedHashMap<String, Object>()
            extarctDatafromExcel(req_sheet, valueRowIndex, map, nonReqColsCount)
            SOAPMessage soapMessage = prepareSOAPXml(req_sheet, map, sheetName,namespaceUri)
            //convert soap xml to string object
            ByteArrayOutputStream stream = new ByteArrayOutputStream()
            soapMessage.writeTo(stream)
            String soapRequest = new String(stream.toByteArray(), "utf-8")
            return soapRequest
        } catch (Throwable te) {
            te.printStackTrace()
            ExtentTestManager.getTest().log(LogStatus.ERROR, "exception occured in invoke_WebService_post method.", te)
        }
    }

    /**
     * This method helps to prepare SOAPMessage object by using req_sheet,excelDataMap objects which contains TestData as (Key,Value) which will be prepared as SOAP child element & its value as textnode
     * @param {req_sheet,excelDataMap,rootBodyElement} {Which will be used to prepare Xml tags using rootBodyElement with all required namespaces}
     * @return SOAPMessage request xml
     */
    SOAPMessage prepareSOAPXml(HashMap<Integer, List<String>> req_sheet, Map<String, Object> excelDataMap, String rootBodyElement,String nameSpace) throws SOAPException, IOException {

        MessageFactory messageFactory = MessageFactory.newInstance(SOAPConstants.SOAP_1_1_PROTOCOL)
        SOAPFactory factory = SOAPFactory.newInstance()
        SOAPMessage soapMessage = messageFactory.createMessage()
        SOAPPart soapPart = soapMessage.getSOAPPart()
        SOAPEnvelope soapEnvelope = soapPart.getEnvelope()
        soapEnvelope.addNamespaceDeclaration("env", "http://schemas.xmlsoap.org/soap/envelope/")
        soapEnvelope.addNamespaceDeclaration("xs", "http://www.w3.org/2001/XMLSchema")

        SOAPHeader header = soapEnvelope.getHeader()
        SOAPElement securityElem = header.addChildElement("Security", "wsse", "http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd")
        SOAPElement usernameTokenElem = securityElem.addChildElement("UsernameToken", "wsse").addAttribute(soapEnvelope.createName("Id", "wsu", "http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-utility-1.0.xsd"), "UsernameToken-1851883569")
        SOAPElement usernameElem = usernameTokenElem.addChildElement("Username", "wsse")
        usernameElem.setTextContent(ConfigProperties.getProp("username2").toString())
        SOAPElement passwordElem = usernameTokenElem.addChildElement("Password", "wsse")
        passwordElem.setAttribute("Type", "http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-username-token-profile-1.0#PasswordText")
        passwordElem.setTextContent(ConfigProperties.getDecryptedProperty("password2","kWUAB/IWYATkW+KCUaVx4Xs+RFTu6Vzr"))
        if (header == null) {
            header = soapEnvelope.addHeader()
        }
        SOAPPart sp = soapMessage.getSOAPPart()
        SOAPEnvelope se = sp.getEnvelope()
        SOAPPart soapPart2 = soapMessage.getSOAPPart()

        // SOAP Envelope
        SOAPEnvelope envelope = soapPart2.getEnvelope()
        SOAPBody soapBody = envelope.getBody()
        SOAPElement rBodyElement
        rBodyElement  = soapBody.addChildElement(rootBodyElement, "",nameSpace)

        for (Map.Entry<String, Object> entry : excelDataMap.entrySet()) {
            prepareTags(req_sheet, rBodyElement, entry, soapMessage)
        }
        soapMessage.saveChanges()

        return soapMessage
    }

    /**
     * Read sheet header row from supplied sheet and sheet row number and store the test data into Hashmap object as Key,Value pair
     * @param sheetName To prepare soap xml with rootBodyElement as sheet name
     * @return HashMap which contains soap request Node attribute & its value as Key,Value pair
     */
    Map<String, Object> extarctDatafromExcel(HashMap<Integer, List<String>> sheetName, int valueRowIndex, Map<String, Object> map, int nonReqColsCount) {
        List<String> headerRowData = sheetName.get(0)
        //Need to change number 9 for End2End and 7 for normal
        for (int columnIndex = 0; columnIndex < headerRowData.size() - nonReqColsCount; columnIndex++) {
            String header = headerRowData.get(columnIndex)
            String[] headersArray = header.split("/")
            pushToMap(map, headersArray, valueRowIndex, columnIndex, sheetName, 0)
        }
        return map
    }

    /**
     * Prepares rBodyElement recursively by appending all child nodes with excel test data values
     * @param{req_sheet,rBodyElement,entry,soapMessage}{Argumentswill be used to prepare SOAPMessage Xml by appending excel column headers as node elements & excel row test data as node value}* @return SOAPElement request root body element
     */
    private Map<String, Object> pushToMap(Map<String, Object> map, String[] headersArray, int valueRowIndex, int columnIndex, HashMap<Integer, List<String>> createListSheet, int index) {

        if (index + 1 < headersArray.length) {
            List<Map<String, Object>> children = (map.get(headersArray[index]) == null) ? new ArrayList<Map<String, Object>>() : ((List<Map<String, Object>>) map.get(headersArray[index]))
            Map<String, Object> existingMap = null
            for (Map<String, Object> e : children) {
                if (e.get(headersArray[index + 1]) != null) {
                    existingMap = e
                    break
                }
            }
            if (existingMap != null) {
                pushToMap(existingMap, headersArray, valueRowIndex, columnIndex, createListSheet, index + 1)
            } else {
                children.add(pushToMap(new LinkedHashMap<String, Object>(), headersArray, valueRowIndex, columnIndex, createListSheet, index + 1))
            }
            map.put(headersArray[index], children)
        } else {
            String cellValue = createListSheet.get(valueRowIndex).get(columnIndex).trim()
            if (cellValue.contains("#random_string")) {
                cellValue = RandomStringGenerator.random_stringgen()
            } else if (cellValue.contains("#random_alphanumeric")) {
                cellValue = RandomStringGenerator.random_AlphaNumeric_stringgen()
            } else if (cellValue.contains("#random_numeric")) {
                cellValue = RandomStringGenerator.random_numeric()
            } else {
                //System.out.println( "[null]\t" );
            }
            //configure cell based methods
            if (cellValue.length() > 0) {
                map.put(headersArray[index], (String) cellValue)
            }
        }
        return map
    }

    /**
     * Prepares rBodyElement recursively by appending all child nodes with excel test data values
     * @param{req_sheet,rBodyElement,entry,soapMessage}{Argumentswill be used to prepare SOAPMessage Xml by appending excel column headers as node elements & excel row test data as node value}* @return SOAPElement request root body element
     */
    private static SOAPElement prepareTags(HashMap<Integer, List<String>> req_sheet, SOAPElement rBodyElement, Map.Entry<String, Object> entry, SOAPMessage soapMessage) throws SOAPException, IOException {
        if (!(entry.getValue() instanceof List)) {
            if (entry.getValue() == null) {
                //SOAPElement metadata_tag = tag.addChildElement(entry.getKey());
            } else if (entry.getValue().toString().contains("|")) {
                String[] string_array = entry.getValue().toString().split(Pattern.quote("|"))
                SOAPElement soapElement = rBodyElement.addChildElement(entry.getKey())
                for (String var : string_array) {
                    soapElement.addChildElement("string").setTextContent(var)
                }
            } else if (entry.getValue().toString().contains("\$")) {
                // read metadatainfos data sheet and return val to this variable
        SOAPElement metadata_tag = rBodyElement.addChildElement(entry.getKey())
                for (int i = 1; i < req_sheet.size(); i++) {
                    SOAPElement metadatainfos_tag = metadata_tag.addChildElement("metadataInfos")
                    metadatainfos_tag.addChildElement("key").setTextContent(req_sheet.get(i).get(0))
                    metadatainfos_tag.addChildElement("value").setTextContent(req_sheet.get(i).get(1))
                    metadatainfos_tag.addChildElement("label").setTextContent(req_sheet.get(i).get(2))
                }
            }
            /*else if (!entry.getKey().contains(':')) {
                rBodyElement.addChildElement(entry.getKey(), "ns").setValue((String) entry.getValue())
            }*/
            else if (entry.getKey().contains(':')) {
                String[] arr = entry.getKey().split(":")
                rBodyElement.addChildElement(arr[1], arr[0]).setValue((String) entry.getValue())
            } else {
                rBodyElement.addChildElement(entry.getKey()).setValue((String) entry.getValue())
            }
        }else if(entry.getKey().toString().contains("/")){
            rBodyElement = rBodyElement.addChildElement(entry.getKey())// head of children tag --> listinfo
            for (int indx = 0; indx < ((List) entry.getValue()).size(); indx++) {
                Map<String, Object> childMap = (Map<String, Object>) ((List) entry.getValue()).get(indx)
                for (Map.Entry<String, Object> childEntry : childMap.entrySet()) {
                    prepareTags(req_sheet, rBodyElement, childEntry, soapMessage) //recursion
                }
            }
        }
        else {
            rBodyElement = rBodyElement.addChildElement(entry.getKey())// head of children tag --> listinfo
            for (int indx = 0; indx < ((List) entry.getValue()).size(); indx++) {
                Map<String, Object> childMap = (Map<String, Object>) ((List) entry.getValue()).get(indx)
                for (Map.Entry<String, Object> childEntry : childMap.entrySet()) {
                    prepareTags(req_sheet, rBodyElement, childEntry, soapMessage) //recursion
                }
            }
        }
        soapMessage.saveChanges()
        return rBodyElement
    }