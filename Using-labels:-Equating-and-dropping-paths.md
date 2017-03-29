
```R
* IMPROVED: umxAPA now reports mode for factor data

data(myFADataRaw, package="OpenMx")
df = cov(myFADataRaw[,1:2], use="com")
manifests = row.names(df)

# Make a model with "_female" in the label suffixes
m1 <- umxRAM("m1", data = mxData(df, type = "cov", numObs = 500), suffix="_female",
   umxPath(var = manifests), # manifest residuals 
   umxPath(unique.bivariate = manifests)
)

# Make a second model, with "_male" suffix, and called "m2"
m2 = umxLabel(m1, suffix="_male", overRideExisting = TRUE, name="m2")

# Put them inside a supermodel
m3 = mxModel("top", m1, m2,
   mxFitFunctionMultigroup(c("m1", "m2"))
)
m3 = mxRun(m3)
parameters(m3)
m5 = umxEquate(m3, master="x1_with_x1_female", slave="x1_with_x1_male", free = T, verbose=T, name="x1var_equate")
m6 = umxEquate(m5, master="x2_with_x2_female", slave="x2_with_x2_male", free = T, verbose=T, name="x2var_equate")
m7 = umxEquate(m6, master="x1_with_x2_female", slave="x1_with_x2_male", free = T, verbose=T, name="x1_x2_cov_equate")
mxCompare(m4, c(m5,m6,m7))
umxSummary(m3)

summary(m4)
```