# Programmatic UI
## Why?
There are three main paths you can take to build out the user interface in your iOS application. `storyboard` `xib` and `programmatic`. There are many benefits to each, but when collaborating on a large project in a git repository you can run into merge conflicts. So as a way to future proof this project, it will be using programmatic UI.

## Structure

### Step 1: Initialize 

Initializing UI is simple, just name the variable and assign a class.

**Example:**
```swift
let exampleView = UIView()
let exampleLabel = UILabel()
```

### Step 2: Setup

Breaking apart the setup makes the code super readable, and easy to refine with updates.

**Example:**
```swift
let exampleView = UIView()
let exampleLabel = UILabel()

override func viewDidLoad() {
    super.viewDidLoad()
    setup()
}

func setup() {
    setupExampleView()
    setupExampleLabel()
}

func setupExampleView() {
    // TODO: Setup exampleView
    view.addSubview(exampleView)
}

func setupExampleLabel() {
    // TODO: Setup exampleLabel
    view.addSubview(exampleLabel)
}
```

### Step 3: Layout

Separating the layout will allow you to focus on constraints and only constraints. Don't forget to use exampleView.`translatesAutoresizingMaskIntoConstraints = false` to use the constraints.

**Example:**
``` swift
let exampleView = UIView()
let exampleLabel = UILabel()

override func viewDidLoad() {
    super.viewDidLoad()
    setup()
}

func setup() {
    setupExampleView()
    setupExampleLabel()
    layout()
}

func setupExampleView() {
    // TODO: Setup exampleView
    exampleView.translatesAutoresizingMaskIntoConstraints = false
    view.addSubview(exampleView)
}

func setupExampleLabel() {
    // TODO: Setup exampleLabel
    examplLabel.translatesAutoresizingMaskIntoConstraints = false
    view.addSubview(exampleLabel)
}

func layout() {
    let constraints = [
        exampleView.leadingAnchor.constraint(equalTo: view.leadingAnchor),
        exampleView.trailingAnchor.constraint(equalTo: view.trailingAnchor),
        exampleView.topAnchor.constraint(equalTo: view.topAnchor),
        exampleView.bottomAnchor.constraint(equalTo: view.bottomAnchor),
        
        exampleLabel.leadingAnchor.constraint(equalTo: exampleView.leadingAnchor, constant: 20),
        exampleLabel.trailingAnchor.constraint(equalTo: exampleView.trailingAnchor, constant: -20),
        exampleLabel.topAnchor.constraint(equalTo: exampleView.topAnchor, constant: 20),
        exampleLabel.bottomAnchor.constraint(equalTo: exampleView.bottomAnchor, constant: -20),
    ]
    NSLayoutConstraint.activate(constraints)
}
```