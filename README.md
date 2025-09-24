# RICO_PA4

# PROBLEM 1

### OVERVIEW

Creating data frames using the pandas library and data wrangling. Isolating data with specific constants such as thier hometown, gender, and a subject grade higher than a specified value.

### CODE

Import the matplot lib and pandas library to your code

    import matplotlib.pyplot as plt
    import pandas as pd

Read the excel file using the `pd.read_excel()` and name the data frame as `df`

    df = pd.read_excel('board2.xlsx')

> df\
> <img width="611" height="938" alt="image" src="https://github.com/user-attachments/assets/6df47001-abc1-4b39-96fb-8bad1cf6ae60" />

**Example:** Vis = [“Name”, “Gender”, “Track”, “Math<70”]; hometown is constant as Visayas.

Create a data frame using `pd.DataFrame()` called `Vis` and use `df.loc[]` to specify the index. Set its first parameter as an index where the Hometown is only Visayas and the Math grade is less than 70. Set the second parameter as the columns Name, Gender, Track, and Math.
    
    Vis = pd.DataFrame(df.loc[(df['Hometown'] == 'Visayas') & (df['Math'] < 70),
                       ['Name','Gender','Track','Math']])
**OUTPUT**
>Vis\
><img width="293" height="125" alt="image" src="https://github.com/user-attachments/assets/3e460782-33dd-4a65-9be6-6e401f32bf07" />


**a.**  Instru = [“Name”, “GEAS”, “Electronics >70”]; where track is constant as
Instrumentation and hometown Luzon.

Create a data frame using `pd.DataFrame` called `Instru` and use `df.loc[]` to specify the index. Set its first parameter as an index where the Track is only Instrumentation and the Electronics Grade is higher than 70. Set the second parameter as the columns Name, GEAS, and Electronics.

    Instru = pd.DataFrame(df.loc[(df['Track'] == 'Instrumentation') & (df['Electronics'] >70),
                          ['Name', 'GEAS', 'Electronics']])
**OUTPUT**

>Instru\
><img width="201" height="155" alt="image" src="https://github.com/user-attachments/assets/1e6092c2-92d4-41f9-b97c-d66309338175" />


**c.** Mindy = [ “Name”, “Track”, “Electronics”, “Average >=55”]; where hometown is
constant as Mindanao and gender Female.

Create a new data frame called `ave` that stores the average grade of each student using `pd.DataFrame()`. Add the Math, Electronics, GEAS, and Communication columns into one column called Average after dividing it by 4. 

    Ave = pd.DataFrame((df['Math'] + df['Electronics'] + df['GEAS'] + df['Communication'])/4, 
                       columns = ['Average'])

>Ave\
><img width="96" height="933" alt="image" src="https://github.com/user-attachments/assets/ced82d91-e198-40bc-8635-c13f07c0c650" />

Add the Average column from the `Ave` data frame to the `df` data frame.

    df['Average'] = Ave['Average']

>df\
><img width="668" height="924" alt="image" src="https://github.com/user-attachments/assets/0d36459c-bcbf-4834-a9aa-9f372bab4273" />

Finally, Create a data frame called `Mindy` and use `df.loc[]` to specify the index. Set its first parameter as an index where the Hometown is only Mindanao, the Gender is only Female, and the Average is greater than or equal to 55. Set the second parameter as the columns Name, Track, Electronics, and Average 

    Mindy = pd.DataFrame(df.loc[(df['Hometown'] == 'Mindanao') & 
                         (df['Average'] >= 55) & 
                         (df['Gender'] == 'Female'), 
                         ['Name','Track','Electronics','Average']])
**OUTPUT**
>Mindy\
><img width="330" height="185" alt="image" src="https://github.com/user-attachments/assets/bbd76362-da19-4004-a62f-bfb7020e536d" />

# PROBLEM 2

### OVERVIEW

Create a visualization that shows how the different features contributes to average grade. It will compare the Average grade of different tracks, genders, and hometowns.


**Track vs Average Grade**

Group the Average Grade by their Track values using `df.groupby()` and get the Average Grade mean value of the corresponding Track, name it AverageByHTrack. Then create a 5x5 figure using matplotlib. Create the bar graph with the index of the group as its first parameter and the values of the group as its second parameter. Name the corresponding elements of the graph.


    AverageByTrack= df.groupby('Track')['Average'].mean()                          
    plt.figure(figsize=(5,5))                                                      
    plt.bar(AverageByTrack.index, AverageByTrack.values, color='Blue')       
    plt.title('Track vs Average Grade')
    plt.xlabel('Track')                                                     
    plt.ylabel('Average Grade')                                                      

**OUPUT**
><img width="453" height="464" alt="image" src="https://github.com/user-attachments/assets/7153ec5c-680d-48ce-a819-476b109ba3ec" />









**Gender vs Average Grade**

Group the Average Grade by their Gender values using `df.groupby()` and get the Average Grade mean value of the corresponding Gender, name it AverageByGender. Then create a 5x5 figure using matplotlib. Create the bar graph with the index of the group as its first parameter and the values of the group as its second parameter. Name the corresponding elements of the graph.


    AverageByGender= df.groupby('Gender')['Average'].mean()                          
    plt.figure(figsize=(5,5))                                                      
    plt.bar(AverageByGender.index, AverageByGender.values, color='Orange')       
    plt.title('Gender vs Average Grade')
    plt.xlabel('Gender')                                                     
    plt.ylabel('Average Grade')        

**OUTPUT**
><img width="452" height="465" alt="image" src="https://github.com/user-attachments/assets/28e56a3b-f5e0-4fcf-8309-9872802f40d0" />









**Hometown vs Average Grade**

Group the Average Grade by their Hometown values using `df.groupby()` and get the Average Grade mean value of the corresponding Hometown, name it AverageByHometown. Then create a 5x5 figure using matplotlib. Create the bar graph with the index of the group as its first parameter and the values of the group as its second parameter. Name the corresponding elements of the graph.

    AverageByHometown= df.groupby('Hometown')['Average'].mean()                          
    plt.figure(figsize=(5,5))                                                      
    plt.bar(AverageByHometown.index, AverageByHometown.values, color='Green')       
    plt.title('Hometown vs Average Grade')
    plt.xlabel('Hometown')                                                     
    plt.ylabel('Average Grade')                                                      

**OUTPUT**
><img width="456" height="466" alt="image" src="https://github.com/user-attachments/assets/8fe44b21-f2a0-4e16-bf7d-1a55cdd80b21" />


**CONCLUSION**

In conclusion, neither track in college, gender, nor hometown contributes to a higher average score in the ECE board exam. The difference of the mean of their corresponding Average scores are negligible to conclude a evident relationship between them.
