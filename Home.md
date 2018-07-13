Welcome to the lib wiki!
`//GetParameterFromAngular`
`public void doGet(HttpServletRequest request, HttpServletResponse response)`
`{`
  `GetParameterFromAngular param = new GetParameterFromAngular();`
	`param.Init(request);`
  `param.Get("id") // example of get`
  `param.Get("id","paramname") // with parameters name from angular post`
`}`
`public void doPost(HttpServletRequest request, HttpServletResponse response)`
`{`
  `GetParameterFromAngular param = new GetParameterFromAngular();`
	`param.Init(request);`
  `param.Get("id") // example of get`
  `param.Get("id","paramname") // with parameters name from angular post`
`}`

`//Note: You must first call the Init(request) before doing Get`
  `GetParameterFromAngular param = new GetParameterFromAngular();`
	`param.Init(request);`
  `param.Get("[membername]");`