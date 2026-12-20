# Stock-Market-Performance-Tracker
#Developed a project based on python libraries to track stock market performance across recent times.
#The following code is for the comparison for stocks of two specific companies(Apple and Amazon).
#All data was taken from NASDAQ's official website. Some changes were made to the csv file (like the name of the columns for convinience).

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.dates as mdates

df1 = pd.read_csv("Apple_stocks.csv")

cols = ["$Close/Last", "$Open", "$High", "$Low"]

for col in cols:
    df1[col] = pd.to_numeric(df1[col].str.replace("$", "",regex = False))

df2 = pd.read_csv("Amazon_stocks.csv")

for col in cols:
    df2[col] = pd.to_numeric(df2[col].str.replace("$", "",regex =ye False))

# Case 1
def AppleStocks():
    print("Recent 5 days of Apple stocks: \n")
    print(df1.head())

    a = df1.head()

    print("")
    print(f"The average closing value for the past 5 days was: {a["$Close/Last"].mean()}$")

    print("First 5 days of Apple stocks: \n")
    print(df1.tail())

    b = df1.tail()

    print("")
    print(f"The average closing value for the first 5 days was: {b["$Close/Last"].mean()}$")

# Case 2
def AmazonStocks():
    print("Recent 5 days of Amazon stocks: \n")
    print(df2.head())

    c = df2.head()

    print("")
    print(f"The average closing value for the past 5 days was: {c["$Close/Last"].mean()}$")

    print("\n")

    d = df2.tail()

    print("First 5 days of Amazon stocks: \n")
    print(df2.tail())

    print("")
    print(f"The average closing value for the first 5 days was: {d["$Close/Last"].mean()}$")

# Case 3
def AllAppleStocks():
    print(df1.to_string())
    print("")
    print(f"The average closing value for Apple stocks was: {df1["$Close/Last"].mean()}$")
    print("")
    print(f"The maximum closing price was: {df1["$Close/Last"].max()}$")
    print("")
    print(f"The minimum closing price was: {df1["$Close/Last"].min()}$")
    print("")
    print(f"The standard deviation from the mean was: {df1["$Close/Last"].std()}$")

# Case 4
def AllAmazonStocks():
    print(df2.to_string())
    print("")
    print(f"The average closing value for Apple stocks was: {df2["$Close/Last"].mean()}$")
    print("")
    print(f"The maximum closing price was: {df2["$Close/Last"].max()}$")
    print("")
    print(f"The minimum closing price was: {df2["$Close/Last"].min()}$")
    print("")
    print(f"The standard deviation from the mean was: {df2["$Close/Last"].std()}$")

# Case 5
def AppleGraph():
    Time = pd.to_datetime(df1["Date"])
    Time = Time[::-1]

    figure, axes = plt.subplots(2)

    # For closing values
    CloseGraph = df1["$Close/Last"].to_numpy()
    CloseGraph = CloseGraph[::-1]

    axes[0].plot(Time, CloseGraph, label="Closing Price")

    # For opening values
    OpenGraph = df1["$Open"].to_numpy()
    OpenGraph = OpenGraph[::-1]
    axes[0].plot(Time, OpenGraph, label="Opening Price")

    # For high values
    HighGraph = df1["$High"].to_numpy()
    HighGraph = HighGraph[::-1]
    axes[0].plot(Time, HighGraph, label="Highest Price")

    # For low values
    LowGraph = df1["$Low"].to_numpy()
    LowGraph = LowGraph[::-1]
    axes[0].plot(Time, LowGraph, label="Lowest Price")

    # Set X-axis limits
    axes[0].set_xlim(Time.min(), Time.max())

    # Set monthly labels
    axes[0].xaxis.set_major_locator(mdates.MonthLocator())
    axes[0].xaxis.set_major_formatter(mdates.DateFormatter("%b"))

    axes[0].set_xlabel("Months", fontsize=20,
                         family="Arial",
                         fontweight="bold",
                         color="darkblue")

    axes[0].set_ylabel("Prices ($)", fontsize=20,
                         family="Arial",
                         fontweight="bold",
                         color="darkblue")

    axes[0].set_title("Apple Stocks", fontsize = 30, fontweight = "bold")

    axes[0].legend()

    #For axes[0,1] which is Volume Graph

    Volume = df1["Volume"].to_numpy()
    Volume = Volume[::-1]

    axes[1].plot(Time, Volume)

    axes[1].set_xlim(Time.min(), Time.max())

    # Set monthly labels
    axes[1].xaxis.set_major_locator(mdates.MonthLocator())
    axes[1].xaxis.set_major_formatter(mdates.DateFormatter("%b"))

    axes[1].set_xlabel("Months", fontsize=20,
                         family="Arial",
                         fontweight="bold",
                         color="darkblue")

    axes[1].set_ylabel("Quantity", fontsize=20,
                         family="Arial",
                         fontweight="bold",
                         color="darkblue")

    axes[1].set_title("Number of stocks bought", fontsize = 30, fontweight = "bold")

    figure.tight_layout()
    plt.show()


#Case 6
def AmazonGraph():
    Time = pd.to_datetime(df2["Date"])
    Time = Time[::-1]

    figure, axes = plt.subplots(2)

    # For closing values
    CloseGraph = df2["$Close/Last"].to_numpy()
    CloseGraph = CloseGraph[::-1]

    axes[0].plot(Time, CloseGraph, label="Closing Price")

    # For opening values
    OpenGraph = df2["$Open"].to_numpy()
    OpenGraph = OpenGraph[::-1]
    axes[0].plot(Time, OpenGraph, label="Opening Price")

    # For high values
    HighGraph = df2["$High"].to_numpy()
    HighGraph = HighGraph[::-1]
    axes[0].plot(Time, HighGraph, label="Highest Price")

    # For low values
    LowGraph = df2["$Low"].to_numpy()
    LowGraph = LowGraph[::-1]
    axes[0].plot(Time, LowGraph, label="Lowest Price")

    # Set X-axis limits
    axes[0].set_xlim(Time.min(), Time.max())

    # Set monthly labels
    axes[0].xaxis.set_major_locator(mdates.MonthLocator())
    axes[0].xaxis.set_major_formatter(mdates.DateFormatter("%b"))

    axes[0].set_xlabel("Months", fontsize=20,
                         family="Arial",
                         fontweight="bold",
                         color="darkblue")

    axes[0].set_ylabel("Prices($)", fontsize=20,
                         family="Arial",
                         fontweight="bold",
                         color="darkblue")

    axes[0].set_title("Amazon Stocks", fontsize = 30, fontweight = "bold")

    axes[0].legend()

    #For axes[1] which is Volume Graph

    Volume = df2["Volume"].to_numpy()
    Volume = Volume[::-1]

    axes[1].plot(Time, Volume)

    axes[1].set_xlim(Time.min(), Time.max())

    # Set monthly labels
    axes[1].xaxis.set_major_locator(mdates.MonthLocator())
    axes[1].xaxis.set_major_formatter(mdates.DateFormatter("%b"))

    axes[1].set_xlabel("Months", fontsize=20,
                         family="Arial",
                         fontweight="bold",
                         color="darkblue")

    axes[1].set_ylabel("Quantity", fontsize=20,
                         family="Arial",
                         fontweight="bold",
                         color="darkblue")

    axes[1].set_title("Number of stocks bought", fontsize = 30, fontweight = "bold")

    figure.tight_layout()
    plt.show()

def CompareMean():
    Companies = np.array(["Apple", "Amazon"])
    Means = np.array([df1["$Close/Last"].mean(), df2["$Close/Last"].mean()])

    plt.bar(Companies, Means)

    plt.xlabel("Companies")
    plt.ylabel("Mean of closing prices($)")
    plt.title("Apple vs Amazon mean")

    plt.plot()
    plt.tight_layout()
    plt.show()

def Compare():
    Time = pd.to_datetime(df2["Date"])
    Time = Time[::-1]

    CloseGraph = df1["$Close/Last"].to_numpy()
    CloseGraph = CloseGraph[::-1]
    plt.plot(Time, CloseGraph, label = "Closing Price (Apple)")

    #For closing values
    CloseGraph2 = df2["$Close/Last"].to_numpy()
    CloseGraph2 = CloseGraph2[::-1]
    plt.plot(Time, CloseGraph2, label = "Closing Price (Amazon)")

    plt.xlim(Time.min(), Time.max())

    ax = plt.gca()

    ax.xaxis.set_major_locator(mdates.MonthLocator())
    ax.xaxis.set_major_formatter(mdates.DateFormatter("%b"))

    plt.xlabel("Months", fontsize = 20,
               family = "Arial",
               fontweight = "bold",
               color = "lightblue")

    plt.ylabel("Prices($)", fontsize = 20,
               family = "Arial",
               fontweight = "bold",
               color = "lightblue")

    plt.title("Apple vs Amazon", fontsize = 40, fontweight = "bold")

    plt.legend()
    plt.tight_layout()
    plt.show()

def DailyReturnsGraph():
    # Apple stock data (arranged in chronological order)
    AppleTime = pd.to_datetime(df1["Date"])[::-1]
    AppleClose = df1["$Close/Last"].to_numpy()[::-1]

    AppleReturns = pd.Series(AppleClose).diff()
    ApplePercentageReturns = pd.Series(AppleClose).pct_change() * 100

    # Amazon stock data (arranged in chronological order)
    AmazonTime = pd.to_datetime(df2["Date"])[::-1]
    AmazonClose = df2["$Close/Last"].to_numpy()[::-1]

    AmazonReturns = pd.Series(AmazonClose).diff()
    AmazonPercentageReturns = pd.Series(AmazonClose).pct_change() * 100

    # Create a 2x2 subplot figure
    figure, axes = plt.subplots(2, 2, figsize=(16, 10))

    # Apple daily returns
    axes[0, 0].plot(AppleTime, AppleReturns, label="Daily Returns")
    axes[0, 0].set_xlim(AppleTime.min(), AppleTime.max())
    axes[0, 0].xaxis.set_major_locator(mdates.MonthLocator())
    axes[0, 0].xaxis.set_major_formatter(mdates.DateFormatter("%b"))
    axes[0, 0].set_xlabel("Months", fontsize=14, family="Arial",
                          fontweight="bold", color="darkblue")
    axes[0, 0].set_ylabel("Daily Returns ($)", fontsize=14, family="Arial",
                          fontweight="bold", color="darkblue")
    axes[0, 0].set_title("Apple Daily Returns", fontsize=20, fontweight="bold")
    axes[0, 0].legend()

    # Apple daily percentage returns
    axes[0, 1].plot(AppleTime, ApplePercentageReturns,
                    label="Daily Percentage Returns")
    axes[0, 1].set_xlim(AppleTime.min(), AppleTime.max())
    axes[0, 1].xaxis.set_major_locator(mdates.MonthLocator())
    axes[0, 1].xaxis.set_major_formatter(mdates.DateFormatter("%b"))
    axes[0, 1].set_xlabel("Months", fontsize=14, family="Arial",
                          fontweight="bold", color="darkblue")
    axes[0, 1].set_ylabel("Daily Percentage Returns (%)", fontsize=14,
                          family="Arial", fontweight="bold", color="darkblue")
    axes[0, 1].set_title("Apple Daily Percentage Returns",
                         fontsize=20, fontweight="bold")
    axes[0, 1].legend()

    # Amazon daily returns
    axes[1, 0].plot(AmazonTime, AmazonReturns, label="Daily Returns")
    axes[1, 0].set_xlim(AmazonTime.min(), AmazonTime.max())
    axes[1, 0].xaxis.set_major_locator(mdates.MonthLocator())
    axes[1, 0].xaxis.set_major_formatter(mdates.DateFormatter("%b"))
    axes[1, 0].set_xlabel("Months", fontsize=14, family="Arial",
                          fontweight="bold", color="darkblue")
    axes[1, 0].set_ylabel("Daily Returns ($)", fontsize=14, family="Arial",
                          fontweight="bold", color="darkblue")
    axes[1, 0].set_title("Amazon Daily Returns", fontsize=20,
                         fontweight="bold")
    axes[1, 0].legend()

    # Amazon daily percentage returns
    axes[1, 1].plot(AmazonTime, AmazonPercentageReturns,
                    label="Daily Percentage Returns")
    axes[1, 1].set_xlim(AmazonTime.min(), AmazonTime.max())
    axes[1, 1].xaxis.set_major_locator(mdates.MonthLocator())
    axes[1, 1].xaxis.set_major_formatter(mdates.DateFormatter("%b"))
    axes[1, 1].set_xlabel("Months", fontsize=14, family="Arial",
                          fontweight="bold", color="darkblue")
    axes[1, 1].set_ylabel("Daily Percentage Returns (%)", fontsize=14,
                          family="Arial", fontweight="bold", color="darkblue")
    axes[1, 1].set_title("Amazon Daily Percentage Returns",
                         fontsize=20, fontweight="bold")
    axes[1, 1].legend()

    figure.suptitle("Daily Returns and Daily Percentage Returns",
                    fontsize=20, fontweight="bold")
    figure.tight_layout()
    plt.show()

if __name__ == "__main__":
    
    print("Welcome to Stock Performance Tracker Program!")
    print("We have the data of two companies: Apple and Amazon (from 11th May to 9th November)")

    choice = input("Do you want to perform an operation? (Yes/No): ")

    while choice == "Yes" or choice == "YES" or choice == "yes":
        print("-------------------------------------------------------------")
        print("Which operation would you like to perform?")
        print("1. Display Apple stock prices. (only first and last 5 days)")
        print("2. Display Amazon stock prices. (only first and last 5 days)")
        print("3. Display Apple stock prices. (past 6 months)")
        print("4. Display Apple stock prices. (past 6 months)")
        print("5. Graphical depiction of Apple stocks.")
        print("6. Graphical depiction of Amazon stocks.")
        print("7. Graphical comparison of mean of stocks of both companies.")
        print("8. Apple vs Amazon stocks through this period.")
        print("9. Daily returns and daily percentage returns.\n")
        operation = int(input(""))
        print("-------------------------------------------------------------") 

        match operation:
            case 1:
                AppleStocks()

            case 2:
                AmazonStocks()

            case 3:
                AllAppleStocks()

            case 4:
                AllAmazonStocks()

            case 5:
                AppleGraph()

            case 6:
                AmazonGraph()

            case 7:
                CompareMean()

            case 8:
                Compare()

            case 9:
                DailyReturnsGraph()

            case _:
                print("Invalid case operation!")

        choice = input("Do you want to perform another operation? (Yes/No): ")

    if choice == "No" or choice == "NO" or choice == "no":
        print("Thank you!")
    else:
        print("Invalid choice!")
