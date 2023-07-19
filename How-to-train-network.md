# Basic training

Network can be trained by yours code using `network-trainer/trainer.cpp`

First, include this file in code:
```c++
#include "trainer.cpp"
```

Next, you need to create instance of `network` class
```c++
network myNetwork;
```
Add layers using `add_layers` method. The only argument is vector<int> containing number of neurons for every layer (first is input layer, last is output layer). For example, for network with 2 input neurons, 1 output and one hidden layer with 3 neurons:
```c++
myNetwork.add_layers({2, 3, 1});
```
You can adjust learning step (default is 0.1):
```c++
myNetwork.learning_rate = 0.05;
```
Now, network is initiated. The most important step is training of that. It's done by train method.
First argument is vector<float> of example input, and second is vector<float> of expected output. It must have size of input and output layer respectively. Repeat it for every element in dataset many times.
```c++
myNetwork.train({0, 0}, {0});
myNetwork.train({0, 1}, {1});
myNetwork.train({1, 0}, {1});
myNetwork.train({1, 1}, {0});
```
Then, you can save network trained model (weights) for usage in JS application.
```c++
cout << get_network_json(); //will display network weights as json
```

## Example
That is example that trains model for XOR gate:
```c++
#include <iostream>
#include "trainer.cpp"
using namespace std;

int main() {
    network myNetwork;
    myNetwork.add_layers({2, 3, 1});
    myNetwork.learning_rate = 0.1;
   
    for(int i = 0; i < 500000; i++) {
        myNetwork.train({0, 0}, {0});
        myNetwork.train({0, 1}, {1});
        myNetwork.train({1, 0}, {1});
        myNetwork.train({1, 1}, {0});
    }

    cout << myNetwork.get_network_json() << "\n";
    return 0;
}
```
It will result with:
```
[[[],[]],[[5.825717,5.714464],[-4.548062,6.727876],[7.320435,-4.725989]],[[18.349030,-13.407712,-13.385520]]]
```