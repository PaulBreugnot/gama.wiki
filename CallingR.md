# Calling R from GAMA models

## Introduction

R language is one of powerful data mining tools, and its community is very large in the world (See the website: http://www.r-project.org/). Adding the R language into GAMA is our strong endeavors to accelerate many statistical, data mining tools into GAMA.


## Table of contents 

* [Introduction](#introduction)
	* [Configuration in GAMA](#configuration-in-gama)
	* [Calling R from GAML](#calling-r-from-gaml)
		* [Calling the built-in operators](#calling-the-built-in-operators)
			* [Example 1](#example-1)
		* [Calling R codes from a text file (.txt) WITHOUT the parameters](#calling-r-codes-from-a-text-file-txt-without-the-parameters)
			* [Example 2](#example-2)
			* [Correlation.R file](#correlationr-file)
		* [Output](#output)
			* [Example 3](#example-3)
			* [RandomForest.R file](#randomforestr-file)



## Configuration in GAMA

1. Install R on your computer: please refer to the R official website (https://www.r-project.org/)[https://www.r-project.org/], or to RStudio if you want in addition a nice IDE (https://www.rstudio.com/)[ttps://www.rstudio.com/].

2. Before running this model, you should install the rJava library in R. In the R (RStudio) console, write:
`install.packages("rJava")` to install the library. To check that the install is correct, you load the library using `library(rJava)` (in the R console). If no error message appears, it means the installation is correct.

3. Note on **MacOSX**, in case of troubles in recent versions of MacOXS, you should first write in a terminal:
```
R CMD javareconf
sudo ln -f -s $(/usr/libexec/java_home)/jre/lib/server/libjvm.dylib /usr/local/lib
```

4. You need to Configure the Environment Variable `R_HOME` (the procedure depends on your OS).
    * **On Windows**,
    * **On Linux**,    
    * **On macOS**, you need to create (or update) the file `environment.plist` in the folder: `~/Library/LaunchAgents/` (for the current user, note that this folder is a hidden folder) or in `/Library/LaunchAgents/` (for all users)
It should look like:
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>Label</key>
    <string>my.startup</string>
    <key>ProgramArguments</key>
    <array>
      <string>sh</string>
      <string>-c</string>
      <string> launchctl setenv R_HOME /Library/Frameworks/R.framework/Resources/ </string>
    </array>
    <key>RunAtLoad</key>
    <true/>
  </dict>
</plist>
```


5. From GAMA 1.8.2, you need to specify the path to the R connector library in the GAMA launching arguments.
To this purpose, you need to add to either (1) the `GAMA.ini` file if you use the release version of GAMA, or (2) the launching configuration (if you use the source code version) the following line: (replace `PATH_TO_R` by the path to R, i.e. the value in `$R_HOME`):
    * **on macOS**:      -Djava.library.path=PATH_TO_R/library/rJava/jri/rlibjri.jnilib
    * **on Windows**:  -Djava.library.path=PATH_TO_R/library/rJava/jri/jri.dll
    * **on Linux**:   -Djava.library.path=PATH_TO_R/library/rJava/jri/libjri.so

As an example, under macOS, you need to add:
```
-Djava.library.path=/Library/Frameworks/R.framework/Resources/library/rJava/jri/
```

## Calling R from GAML

### Before computation

Any agent aiming at using R to some computation needs to by provided with the `RSkill`.

Before calling any computation, this agent needs to start a connection with the R software.

As an example, if we want  that the `global` agent can use R, we need to have the following minimal model:

```
global skills: [RSkill] {
   init {
      do startR;
   }
}
```

### Compute








## Calling R from GAML

### Calling the built-in operators

#### Example 1

```
model CallingR

global {
	list X <- [2, 3, 1];
	list Y <- [2, 12, 4]; 

	list result;
	
	init{
		write corR(X, Y); // -> 0.755928946018454
		write meanR(X); // -> 2.0
	}
}
```


### Calling R codes from a text file (**.R,**.txt) WITHOUT the parameters

Using **R\_compute(String RFile)** operator. This operator DOESN'T ALLOW to add any parameters form the GAML code. All inputs is directly added into the R codes.
**Remarks**: Don't let any white lines at the end of R codes. **R\_compute** will return the last variable of R file, this parameter can be a basic type or a list.  Please ensure that the called packages must be installed before using.

#### Example 2 
```
model CallingR

global
{
	list result;

	init{
		result <- R_compute("C:/YourPath/Correlation.R");
		write result at 0;
	}
}
```
Above syntax is deprecated, use following syntax with R_file instead of R_compute:

```
model CallingR

global
{
	file result;

	init{
		result <- R_file("C:/YourPath/Correlation.R");
		write result.contents;
	}
}
```
#### Correlation.R file
```
x <- c(1, 2, 3)

y <- c(1, 2, 4)

result <- cor(x, y, method = "pearson")
```

### Output

`result::[0.981980506061966]`


#### Example 3
```
model CallingR

global
{
	list result;

	init{
		result <- R_compute("C:/YourPath/RandomForest.R");

		write result at 0;
	}
}
```

#### RandomForest.R file

```
# Load the package:

library(randomForest)

# Read data from iris:

data(iris)

nrow<-length(iris[,1])

ncol<-length(iris[1,])

idx<-sample(nrow,replace=FALSE)

trainrow<-round(2*nrow/3)

trainset<-iris[idx[1:trainrow],]

# Build the decision tree:

trainset<-iris[idx[1:trainrow],]

testset<-iris[idx[(trainrow+1):nrow],]

# Build the random forest of 50 decision trees:

model<-randomForest(x= trainset[,-ncol], y= trainset[,ncol], mtry=3, ntree=50)

# Predict the acceptance of test set: 

pred<-predict(model, testset[,-ncol], type="class")

# Calculate the accuracy:

acc<-sum(pred==testset[, ncol])/(nrow-trainrow)
```

#### Output

`acc::[0.98]`

### Calling R codes from a text file (.R, .txt) WITH the parameters

Using **R\_compute\_param(String RFile, List vectorParam)** operator. This operator ALLOWS to add the parameters from the GAML code.

**Remarks**: Don't let any white lines at the end of R codes. **R\_compute\_param** will return the last variable of R file, this parameter can be a basic type or a list. Please ensure that the called packages must be installed before using.

#### Example 4

```
model CallingR

global
{
	list X <- [2, 3, 1];
	list result;

	init{
		result <- R_compute_param("C:/YourPath/Mean.R", X);
		write result at 0;
	}
}
```

#### Mean.R file

`result <- mean(vectorParam)`

### Output

`result::[3.33333333333333]`

#### Example 5

```
model CallingR

global {
	list X <- [2, 3, 1];
	list result;
	
        init{
		result <- R_compute_param("C:/YourPath/AddParam.R", X);
		write result at 0;
	}
}
```

#### AddParam.R file

`v1 <- vectorParam[1]`

`v2<-vectorParam[2]`

`v3<-vectorParam[3]`

`result<-v1+v2+v3`

#### Output

`result::[10]`

[//]: # (endConcept|call_r)