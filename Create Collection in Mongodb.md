# How to create a collection in mongodb?

To create a mongodb collection in nestjs we go through the following steps

1. We create a document class which represents a document in the collection
2. then we create a schema from the document-class
3. then we need to register it to the module using forFeature
4. the name of the model in the repository constructor and module's forFeature has to be same

    ```javascript
   // tasks.repository.ts
   constructor(@InjectModel('task') taskModel: Model<TaskDocument>){}
   ```

   ```javascript
   // tasks.module.ts
   DatabaseModule.forFeature([
      {
        name: 'task',
        schema: TaskSchema,
      },
    ]),

   ```
