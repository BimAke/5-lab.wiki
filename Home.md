Welcome to the 5-lab wiki!
#function 2
# Dictionary of movies


from pydoc import describe


movies = [
{
"name": "Usual Suspects", 
"imdb": 7.0,
"category": "Thriller"
},
{
"name": "Hitman",
"imdb": 6.3,
"category": "Action"
},
{
"name": "Dark Knight",
"imdb": 9.0,
"category": "Adventure"
},
{
"name": "The Help",
"imdb": 8.0,
"category": "Drama"
},
{
"name": "The Choice",
"imdb": 6.2,
"category": "Romance"
},
{
"name": "Colonia",
"imdb": 7.4,
"category": "Romance"
},
{
"name": "Love",
"imdb": 6.0,
"category": "Romance"
},
{
"name": "Bride Wars",
"imdb": 5.4,
"category": "Romance"
},
{
"name": "AlphaJet",
"imdb": 3.2,
"category": "War"
},
{
"name": "Ringing Crime",
"imdb": 4.0,
"category": "Crime"
},
{
"name": "Joking muck",
"imdb": 7.2,
"category": "Comedy"
},
{
"name": "What is the name",
"imdb": 9.2,
"category": "Suspense"
},
{
"name": "Detective",
"imdb": 7.0,
"category": "Suspense"
},
{
"name": "Exam",
"imdb": 4.2,
"category": "Thriller"
},
{
"name": "We Two",
"imdb": 7.2,
"category": "Romance"
}
]

#1
def is_above_5_5(movies):
    if movie.imdb_score > 5.5:
        return True
    else:
        return False
#2
def get_high_score_movies(movie_list):
    high_score_movies = []
    for movie in movie_list:
        if movie.imdb_score > 5.5:
            high_score_movies.append(movie)
    return high_score_movies
#3
def get_movies_by_category(movie_list, category):
    movies_by_category = []
    for movie in movie_list:
        if movie.category == category:
            movies_by_category.append(movie)
    return movies_by_category
#4
def compute_average_imdb_score(movie_list):
    total_score = 0
    num_movies = len(movie_list)
    
    for movie in movie_list:
        total_score += movie.imdb_score
    
    average_score = total_score / num_movies
    return average_score    
#5
def compute_average_imdb_score(movie_list, category):
    total_score = 0
    num_movies = 0
    
    for movie in movie_list:
        if movie.category == category:
            total_score += movie.imdb_score
            num_movies += 1
    
    if num_movies == 0:
        return 0
    
    average_score = total_score / num_movies
    return average_score

#1
def convert_grams_to_ounces(grams):
    ounces = 28.3495231 * grams
    return ounces
grams = 100
ounces = convert_grams_to_ounces(grams)
print(f"{grams} grams is equal to {ounces} ounces.")
#2
def convert_fahrenheit_to_celsius(fahrenheit):
    celsius = (5 / 9) * (fahrenheit - 32)
    return celsius
fahrenheit = 80
celsius = convert_fahrenheit_to_celsius(fahrenheit)
print(f"{fahrenheit} degrees Fahrenheit is equal to {celsius:.2f} degrees Celsius.")
#3
def solve(numheads, numlegs):
    for numchickens in range(numheads + 1):
        numrabbits = numheads - numchickens
        if (2 * numchickens) + (4 * numrabbits) == numlegs:
            return numchickens, numrabbits
    return None
#4
def filter_prime(numbers):
    def is_prime(num):
        if num < 2:
            return False
        for i in range(2, int(num**0.5) + 1):
            if num % i == 0:
                return False
        return True

    prime_numbers = []
    for num in numbers:
        if is_prime(num):
            prime_numbers.append(num)

    return prime_numbers

#1
class StringManipulator:
    def __init__(self):
        self.string = ""
    
    def getString(self):
        self.string = input("Enter a string: ")
    
    def printString(self):
        print(self.string.upper())

#2
class Shape:
    def __init__(self):
        self.area = 0
    
    def calculate_area(self):
        print("Area of the shape is:", self.area)


class Square(Shape):
    def __init__(self, length):
        super().__init__()
        self.length = length
    
    def calculate_area(self):
        self.area = self.length ** 2
        super().calculate_area()

#3
class Rectangle(Shape):
    def __init__(self, length, width):
        super().__init__()
        self.length = length
        self.width = width
    
    def calculate_area(self):
        self.area = self.length * self.width
        super().calculate_area()
rectangle = Rectangle(4, 5)
rectangle.calculate_area()

#4
import math

class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    def show(self):
        print(f"Coordinates of the point: ({self.x}, {self.y})")
    
    def move(self, new_x, new_y):
        self.x = new_x
        self.y = new_y
    
    def dist(self, other_point):
        distance = math.sqrt((self.x - other_point.x)**2 + (self.y - other_point.y)**2)
        return distance

point1 = Point(2, 3)
point1.show()
point1.move(5, 7)
point1.show()
point2 = Point(1, 1)
distance = point1.dist(point2)
print(distance)
#5
class Account:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance
    
    def deposit(self, amount):
        self.balance += amount
        print(f"Deposited {amount} into the account. New balance: {self.balance}")
    
    def withdraw(self, amount):
        if amount > self.balance:
            print("Insufficient funds. Withdrawal denied.")
        else:
            self.balance -= amount
            print(f"Withdrew {amount} from the account. New balance: {self.balance}")

#6
def is_prime(num):
    if num < 2:
        return False
    for i in range(2, int(num**0.5) + 1):
        if num % i == 0:
            return False
    return True

nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

prime_nums = list(filter(lambda x: is_prime(x), nums))

print(prime_nums)