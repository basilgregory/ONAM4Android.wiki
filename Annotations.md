# Lifecycle functions

**ONAM** has support for four types of lifecycle functions, that you can make use of to do validations, pre or post processing.

There are 2 major operations in any database, One is insert and  other is update

**ONAM** provides @BeforeCreate, @AfterCreate, @BeforeUpdate, @AfterUpdate.

You may define any number of functions and tag them with the above annotations (one for each function).

Lets say you want to set created_at and updated_at fields only just before insertion to database.
```
    @BeforeCreate
    public void settingTimeStamps(){
        this.created_at = System.currentTimeMillis();
        this.update_at = System.currentTimeMillis();
    }
```
Or separately,
```
    @BeforeCreate
    public void setCreatedAt(){
        this.created_at = System.currentTimeMillis();
    }
    @BeforeCreate
    public void setUpdatedAt(){
        this.update_at = System.currentTimeMillis();
    }
```

Both functions will be executed before insertion, in no particular order.

@AfterCreate will be executed after insertion to the database.
@BeforeUpdate will be executed before update to the database.
@AfterUpdate will be executed after update to the database.

The changes done by @BeforeCreate and @BeforeUpdate functions are persistent.