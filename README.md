# File-Upload-and-Email-it-as-Attachment-with-Email-Body-in-oracle-APEX

 - Create a send email page & create 4 Items as like (P12_EMAIL_TO`text field`, P12_SUBJECT`text field`, P12_EMAIL_BODY`rich text edito`, P12_ATTACHMENT `BLOB` And One Button `Send_email`
  

  ## Create a send email with process with Attachment

 - Construct the HTML email body
  
```plsql code

DECLARE
    l_body_html VARCHAR2(5000);
    v_email_id NVARCHAR2(200);
    v_code NVARCHAR2(1000);
    v_mobile NVARCHAR2(50);
    email_id NUMBER;
    l_rte_value VARCHAR2(4000);

BEGIN
    -- Set the rich text editor value
    l_rte_value := :P12_EMAIL_BODY;
    -- Construct the HTML email body
    l_body_html := ' <html lang="en-US">
    <head>
        <meta charset="UTF-8">
        <title>Forgot</title>
    </head>
    <body>
        <style type="text/css">
        </style>
        <div style="padding:50px 20px 200px; background-color:#d0d0d0;">
            <div class="container">
                <div class="col-md-2"></div>
                <div class="col-md-8">
                    <div style="width:880px; min-height:760px; background-color:#fff; border:1px solid #0982c7; box-shadow:2px 2px 2px #a5a5a5;">
                        <div class="row">
                            <div style="max-width:700px !important; margin:0px auto; border:0px none !important">
                                <div id="img" style="text-align:left; float:left;">
                                    <img src="#APP_FILES#download.jpeg" alt="Logo" class="logo">
                                </div>
                                <div style="text-align:left;">
                                    <b>Demo Hospital</b><br> 152/12, Dhaka, Bangladesh
                                </div>
                                </br></br>
                            </div>
                            <div class="row">
                                <hr style="width:92%; background-color:#ccc; height:2px; margin:0px auto; padding-bottom:0px;" />
                                <div>' || l_rte_value || '</div>
                                <hr style="width:92%; background-color:#ccc; height:2px; margin:0px auto; padding-bottom:0px;"/>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col-md-2"></div>
            </div>
        </div>
    </body>
    </html> ';


```
## Create or recreate the collection

```plsql code

    APEX_COLLECTION.CREATE_OR_TRUNCATE_COLLECTION(p_collection_name => 'EMAIL_ATTACHMENTS');

    -- Add files from apex_application_temp_files to the collection
    FOR file_rec IN (SELECT BLOB_CONTENT, NAME, MIME_TYPE FROM apex_application_temp_files where name= :P12_ATTACHMENT) LOOP
        APEX_COLLECTION.ADD_MEMBER(
            p_collection_name => 'EMAIL_ATTACHMENTS',
            p_c001 => file_rec.NAME,
            p_c002 => file_rec.MIME_TYPE,
            p_blob001 => file_rec.BLOB_CONTENT
        );
    END LOOP;
```

## Send the email with the constructed HTML body
 
 - send email process
```send email process
    email_id := APEX_MAIL.SEND(
        p_to        => :P12_EMAIL_TO,
        p_from      => 'no-reply@demo.com.bd',
        p_body      => l_body_html,
        p_body_html => l_body_html,
        p_subj      => :P12_SUBJECT
    );
```

## Attach files from the collection to the email

- Attach files from the collection to the email
- 
```send Attach process
    FOR file_rec IN (
        SELECT SEQ_ID, C001 AS FILE_NAME, C002 AS MIME_TYPE, BLOB001 AS BLOB_CONTENT 
        FROM APEX_COLLECTIONS
        WHERE COLLECTION_NAME = 'EMAIL_ATTACHMENTS'
    ) LOOP
        APEX_MAIL.ADD_ATTACHMENT(
            p_mail_id    => email_id,
            p_attachment => file_rec.BLOB_CONTENT,
            p_filename   => file_rec.FILE_NAME,
            p_mime_type  => file_rec.MIME_TYPE
        );
    END LOOP;

    -- Commit to send the email
    APEX_MAIL.PUSH_QUEUE();

   END;
```

## combine send email process with Attachment

```combine plsql code



DECLARE
    l_body_html VARCHAR2(5000);
    v_email_id NVARCHAR2(200);
    v_code NVARCHAR2(1000);
    v_mobile NVARCHAR2(50);
    email_id NUMBER;
    l_rte_value VARCHAR2(4000);

BEGIN
    -- Set the rich text editor value
    l_rte_value := :P12_EMAIL_BODY;
    -- Construct the HTML email body
    l_body_html := ' <html lang="en-US">
    <head>
        <meta charset="UTF-8">
        <title>Forgot</title>
    </head>
    <body>
        <style type="text/css">
        </style>
        <div style="padding:50px 20px 200px; background-color:#d0d0d0;">
            <div class="container">
                <div class="col-md-2"></div>
                <div class="col-md-8">
                    <div style="width:880px; min-height:760px; background-color:#fff; border:1px solid #0982c7; box-shadow:2px 2px 2px #a5a5a5;">
                        <div class="row">
                            <div style="max-width:700px !important; margin:0px auto; border:0px none !important">
                                <div id="img" style="text-align:left; float:left;">
                                    <img src="#APP_FILES#download.jpeg" alt="Logo" class="logo">
                                </div>
                                <div style="text-align:left;">
                                    <b>Demo Hospital</b><br> 152/12, Dhaka, Bangladesh
                                </div>
                                </br></br>
                            </div>
                            <div class="row">
                                <hr style="width:92%; background-color:#ccc; height:2px; margin:0px auto; padding-bottom:0px;" />
                                <div>' || l_rte_value || '</div>
                                <hr style="width:92%; background-color:#ccc; height:2px; margin:0px auto; padding-bottom:0px;"/>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col-md-2"></div>
            </div>
        </div>
    </body>
    </html> ';


    
    APEX_COLLECTION.CREATE_OR_TRUNCATE_COLLECTION(p_collection_name => 'EMAIL_ATTACHMENTS');

    -- Add files from apex_application_temp_files to the collection
    FOR file_rec IN (SELECT BLOB_CONTENT, NAME, MIME_TYPE FROM apex_application_temp_files where name= :P12_ATTACHMENT) LOOP
        APEX_COLLECTION.ADD_MEMBER(
            p_collection_name => 'EMAIL_ATTACHMENTS',
            p_c001 => file_rec.NAME,
            p_c002 => file_rec.MIME_TYPE,
            p_blob001 => file_rec.BLOB_CONTENT
        );
    END LOOP;

     --send email

        email_id := APEX_MAIL.SEND(
        p_to        => :P12_EMAIL_TO,
        p_from      => 'no-reply@demo.com.bd',
        p_body      => l_body_html,
        p_body_html => l_body_html,
        p_subj      => :P12_SUBJECT
    );

--Attach files from the collection to the email

   FOR file_rec IN (
        SELECT SEQ_ID, C001 AS FILE_NAME, C002 AS MIME_TYPE, BLOB001 AS BLOB_CONTENT 
        FROM APEX_COLLECTIONS
        WHERE COLLECTION_NAME = 'EMAIL_ATTACHMENTS'
    ) LOOP
        APEX_MAIL.ADD_ATTACHMENT(
            p_mail_id    => email_id,
            p_attachment => file_rec.BLOB_CONTENT,
            p_filename   => file_rec.FILE_NAME,
            p_mime_type  => file_rec.MIME_TYPE
        );
    END LOOP;

    -- Commit to send the email
    APEX_MAIL.PUSH_QUEUE();

```



 # Thank you
 ## Sanjay Sikder
