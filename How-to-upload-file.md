Uploading files is a simple task with pxp-nd, here is an example:

<pre>
import {
    Controller,
    Model, __, Log, Post, DbSettings, ReadOnly, Get, Authentication
} from '@pxp-nd/core';

class Test extends Controller { 
    @Authentication(false)
    @Post()
    async  uploadFileToS3(params: Record<string, unknown>, manager: EntityManager): Promise<any> {
         console.log(params)
         let myFile : any  = params.myFile;
         //move to the final path  (you need to have a folder called upload_folder in the root of you project (chmod 665  need verify)
         await __( myFile.mv('./upload_folder/' + myFile.name));
         return {success: false, message: `test uploal dfile`} 
    }
}
</pre>


You could test from postman a added a file with the variable name myFile



