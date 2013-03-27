
```R

data(myFADataRaw, package="OpenMx")
df = cov(myFADataRaw[,1:2], use="com")
manifests = row.names(df)

m1 <- mxModel("m1", type="RAM",
	manifestVars = manifests,
    mxPath(from = manifests, arrows = 2), # manifest residuals 
	mxPath(from=manifests, connect="unique.bivariate", arrows=2, free=T, values=1),
	mxData(df, type = "cov", numObs = 500)
)
m1 = umxLabel(m1, suffix="_m1")
m1 = mxRun(umxStart(m1))

m2 = mxModel(m1, name="m2")
m2 = umxLabel(m2, suffix="_m2")
m4 = mxModel("top", m1, m2,
	mxAlgebra(name="profit", expression = m1.objective + m2.objective),
	mxAlgebraObjective(algebra="profit", numObs= NA, numStats=NA)
)
m4 = mxRun(m4)
names(omxGetParameters(m4))
m5 = mxRun(umxEquate(m4, master="x1_with_x1_m1", slave="x1_with_x1_m2", free = T, verbose=T, name="m4_x1var"))
m6 = mxRun(umxEquate(m5, master="x2_with_x2_m1", slave="x2_with_x2_m2", free = T, verbose=T, name="m4_x1_2_var"))
m7 = mxRun(umxEquate(m6, master="x1_with_x2_m1", slave="x1_with_x2_m2", free = T, verbose=T, name="m4_x1_2_cov_var"))
mxCompare(m4, c(m5,m6,m7))
umxReportFit(m4)

summary(m4)
```