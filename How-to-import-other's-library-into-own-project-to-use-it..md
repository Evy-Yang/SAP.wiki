Prerequisites： the dependency project has to been deployed to cloud. 

Such as Project A has deploy to cloud, and this url of this project in cloud is : https://ld3923.wdf.sap.corp:51060

1. Register it
2. Require it
3. New it.


              jQuery.sap.registerResourcePath("com/sap/ec/communicationphone", "https://ld3923.wdf.sap.corp:51060/webapp");
			try {

				jQuery.sap.require("com.sap.ec.communicationphone.Component");
			} catch (e) {

				console.log(e);
				sap.m.MessageToast.show("load phone failed");

				return;
			}



var phoneController = new com.sap.ec.communicationphone.Phone();
