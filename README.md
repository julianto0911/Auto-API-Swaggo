# Auto-API-Swaggo
Step by step on how to create automatic documentation for your api using swaggo

1. Install following packages into your computer :
- go install github.com/swaggo/swag/cmd/swag@latest
- go get github.com/swaggo/gin-swagger@latest
- go get github.com/swaggo/files@latest

2. Start your coding, add handler, usecase, repository of your own
3. I have folder named dto (data transfer object), used to store struct that will be used on json binding
4. First move is to add comment to one of the dto like below :

    ```go   
    // swagger:model InputBrand
    type InputBrand struct {
        // Optional; server generates if empty
        // example: 5a3f99f5-44d0-4a0e-99a0-1d6a5f9d0e0c
        UUID string `json:"uuid,omitempty"`
        // required: true
        // example: Balenciaga
        BrandName string `json:"brand_name" validate:"required"`
        // example: Italy brand
        Description string `json:"description"`
    }
    ```

    Explanation : 
    - //swagger:model InputBrand >> naming the model
    - // Optional; server generates if empty >> means the variable is optional 
    - //example >> give example of what the value of the variable should be
    - You can find full documentation on https://swagger.io/docs/

5. The next step is creating comments for your gin handler (i use gin, you can use other package to your own taste). Below is the example of the comments on handler
    ```go

    // CreateBrand handles brand creation.
    //
    // @Summary     Create brand
    // @Description Create a new brand and return minimal view
    // @Tags        Brand
    // @Accept      json
    // @Produce     json
    // @Param       body body dto.InputBrand true "Brand payload"
    // @Success     200 {object} dto.AdaptorResponse
    // @Failure     400 {object} dto.AdaptorResponse
    // @Router      /brands [post]
    func (adp *adpBrand) CreateBrand(c *gin.Context) {}

    ```
    You can add more @Success or @Failure tags to your comments, as my api only return either 200 (success) or failure(400) for its http status code.

6. Next step would be adding comment on your main.go, below is the example : 
    ```go
    // @title        Inventory API
    // @version      0.0.0
    // @description  ERP Inventory endpoints.
    // @BasePath     /
    // @schemes      http
    // @securityDefinitions.apikey BearerAuth
    // @in header
    // @name Authorization

    package main

    import (
        "app/cmd"
        ...
    ```

7. Next we generate the documentation using command in cli : **$(GOPATH)/bin/swag init --parseDependency --parseInternal --output ./docs**
   
   `Explanation : Previously we install swaggo to our system, and using that application you can create documentation automatically that is stored inside /docs folder of your application`

   You can also create makefile like below to make your life easier : 
   ```makefile
    SWAG := $(GOPATH)/bin/swag
    docs:
	    $(SWAG) init --parseDependency --parseInternal --output ./docs
   ```

   And run **make docs** in your cli to update your documentation

8. Next we add documentation path to your routes. Before that, you need to import packages needed in your routing file.
    ```go
    import(
        swaggerFiles "github.com/swaggo/files"
        ginSwagger "github.com/swaggo/gin-swagger"

        _ "app/docs"
    ) 
    ...

    ```

9. Add documentation routing to the router 
    ```go
    //swagger api documentation
	router.GET("/swagger/*any", ginSwagger.WrapHandler(swaggerFiles.Handler))
    ```

10. Run main.go and access {your base url}/swagger/docs/index.html. Done! you have your own api documentation.