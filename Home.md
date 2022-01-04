# ### # Tags in Jahia applications employing java

## In the java folder and then on the com and halloCollar folders; locate the program halloCollarTag.java, whose content is:

### package com.halocollar;
###  
### import java.io.IOException;
###  
### import javax.servlet.jsp.JspException;
### import javax.servlet.jsp.tagext.SimpleTagSupport;
### import org.apache.commons.logging.Log;
### import org.apache.commons.logging.LogFactory;

###  

### public class HelloWorldTag extends SimpleTagSupport
### {
###   private String message;
###   
###   private String receiver;
###   
###     @Override
###     public void doTag () throws JspException, IOException
###     {
###         getJspContext (). getOut (). print (message + "" + "[" + receiver + "]");
###     }
###   
###   public void setMessage (String message)
###     {
###       this.message = message;
###     }
###   
###   public void setReceiver (String receiver)
###     {
###       this.receiver = receiver;
###     }
###  
### }

## Then, within the content of the resources folder, you will find the META-INF folder, in which it must be built in the TLD extension file (TAG LIBRARY DESCRIPTOR), if such file exists, then attach the definition of the TAG.

### <? xml version = "1.0" encoding = "UTF-8"?>

### <taglib xmlns = "http://java.sun.com/xml/ns/j2ee"
###         xmlns: xsi = "http://www.w3.org/2001/XMLSchema-instance"
###         xsi: schemaLocation = "http://java.sun.com/xml/ns/j2ee http://java.sun.com/xml/ns/j2ee/web-jsptaglibrary_2_0.xsd"
###         version = "2.0">

###     <display-name> Jahia Tag Library </display-name>
###     <tlib-version> 1.0.0-SNAPSHOT </tlib-version>
###     <short-name> hc </short-name>
###     <uri> http://www.halocollar.com/tags </uri>
###     <tag>
###             <name> HelloWorld </name>
###             <tagclass> com.halocollar.HelloWorldTag </tagclass>
###             <info> Print HelloWorld </info>
###             <body-content> java.lang.String </body-content>
###             <attribute>
###             <name> message </name>
###                 <rtexprvalue> true </rtexprvalue>
###             <description> property not required with initial message </description>
###             </attribute>
###             <attribute>
###             <name> receiver </name>
###                 <rtexprvalue> true </rtexprvalue>
###             <description> property not required with name s receiver </description>
###             </attribute>
###     </tag>
###     <function>
###         <description> </description>
###         <name> </name>
###         <function-class> </function-class>
###         <function-signature> </function-signature>
###         <example> </example>
###     </function>
### </taglib>

## The specific definition is given by:

###     <tag>
###             <name> HelloWorld </name>
###             <tagclass> com.halocollar.HelloWorldTag </tagclass>
###             <info> Print HelloWorld </info>
###             <body-content> java.lang.String </body-content>
###             <attribute>
###             <name> message </name>
###                 <rtexprvalue> true </rtexprvalue>
###             <description> property not required with initial message </description>
###             </attribute>
###             <attribute>
###             <name> receiver </name>
###                 <rtexprvalue> true </rtexprvalue>
###             <description> property not required with name s receiver </description>
###             </attribute>
###     </tag>

## Finally, grab the JSP file from the view or any of its elements and / or components to include it.
## For your reference in the initial part.
###  <% @ taglib prefix = "hc" uri = "http://www.halocollar.com/tags"%>
## Already in the body of a template or as part of a component:
### <hc: HelloWorld message = "Hello my dear" receiver = "XXX" />
