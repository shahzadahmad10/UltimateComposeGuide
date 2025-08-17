# Jetpack Compose Interview Questions & Answers

## Key Takeaways for Compose Interviews

### Must-Know Topics:
1. **Recomposition and Performance** - Understanding when and why recomposition happens
2. **State Management** - Different types of state and when to use each
3. **Side Effects** - LaunchedEffect, DisposableEffect, and proper cleanup
4. **Testing** - How to write effective UI tests for Compose
5. **Interoperability** - Working with existing View-based code
6. **Architecture** - MVVM patterns with Compose

### Common Interview Questions You Should Practice:

**Code Writing Questions:**
- "Build a ride booking screen with destination input and ride type selection"
- "Implement a lazy list with pagination for ride history"
- "Create a custom layout for a ride card"
- "Add animations to a ride status indicator"

**Architecture Questions:**
- "How would you structure a large Compose application?"
- "How do you handle navigation in a complex app flow?"
- "Explain your approach to testing Compose screens"

**Performance Questions:**
- "How do you optimize a list with thousands of items?"
- "What causes unnecessary recompositions and how do you prevent them?"
- "How do you handle complex state in a performant way?"

### Pro Tips for the Interview:
1. **Write working code** - Don't just describe, actually implement
2. **Explain your reasoning** - Why did you choose a particular approach?
3. **Consider edge cases** - What happens with empty states, errors, loading?
4. **Discuss trade-offs** - Every decision has pros and cons
5. **Show testing knowledge** - How would you test what you just built?

Practice building real components and be prepared to walk through your code line by line. Good luck with your Careem interview!

## 1. Fundamentals & Core Concepts

### Q: What is Jetpack Compose and how does it differ from the traditional View system?

**Answer:**
Jetpack Compose is Android's modern declarative UI toolkit that simplifies UI development.

**Key Differences:**

| Traditional Views | Jetpack Compose |
|-------------------|-----------------|
| Imperative (how to do) | Declarative (what to show) |
| XML + Kotlin/Java | Pure Kotlin |
| findViewById, manual updates | Automatic UI updates |
| Fragment transactions | Navigation component |
| Complex state management | Built-in state management |

```kotlin
// Traditional View approach
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        
        val textView = findViewById<TextView>(R.id.textView)
        val button = findViewById<Button>(R.id.button)
        
        button.setOnClickListener {
            textView.text = "Button clicked!"
        }
    }
}

// Compose approach
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            var text by remember { mutableStateOf("Hello") }
            
            Column {
                Text(text = text)
                Button(onClick = { text = "Button clicked!" }) {
                    Text("Click me")
                }
            }
        }
    }
}
```

### Q: Explain the Compose compilation process and how @Composable functions work.

**Answer:**
The Compose compiler transforms @Composable functions into state machines that can efficiently update the UI.

**Compilation Process:**
1. **Compose Compiler Plugin** analyzes @Composable functions
2. **Transforms functions** to track state and dependencies
3. **Generates code** for recomposition and skipping
4. **Creates slot table** for efficient UI tree management

```kotlin
// What you write
@Composable
fun Greeting(name: String) {
    Text("Hello $name")
}

// What the compiler generates (simplified)
fun Greeting(name: String, composer: Composer, changed: Int) {
    composer.startRestartGroup()
    
    if (changed and 0b1 == 0) {
        // Skip recomposition if name hasn't changed
        composer.skipToGroupEnd()
        return
    }
    
    Text("Hello $name", composer, 0)
    composer.endRestartGroup()
}
```

### Q: What is recomposition and when does it occur?

**Answer:**
Recomposition is the process of re-executing composable functions when their input parameters or state changes.

**When Recomposition Occurs:**
- State objects change (mutableStateOf)
- Parameters passed to composable change
- External state sources notify changes

**Recomposition Behavior:**
```kotlin
@Composable
fun UserProfile(user: User) {
    var expanded by remember { mutableStateOf(false) }
    
    Column {
        // This recomposes when 'user' changes
        Text("Name: ${user.name}")
        
        // This recomposes when 'expanded' changes
        if (expanded) {
            Text("Email: ${user.email}")
        }
        
        // This triggers recomposition of 'expanded'
        Button(onClick = { expanded = !expanded }) {
            Text(if (expanded) "Hide" else "Show")
        }
    }
}
```

**Optimization:**
```kotlin
@Composable
fun ExpensiveComposable(data: Data) {
    // Expensive calculation - will recompute on every recomposition
    val expensiveResult = calculateExpensiveValue(data)
    
    Text(expensiveResult)
}

// Optimized version
@Composable
fun OptimizedComposable(data: Data) {
    // Only recalculates when 'data' changes
    val expensiveResult = remember(data) {
        calculateExpensiveValue(data)
    }
    
    Text(expensiveResult)
}
```

## 2. State Management

### Q: Explain different types of state in Compose and when to use each.

**Answer:**

#### 1. **remember** - Local component state
```kotlin
@Composable
fun Counter() {
    var count by remember { mutableStateOf(0) }
    
    Button(onClick = { count++ }) {
        Text("Count: $count")
    }
}
```

#### 2. **rememberSaveable** - Survives configuration changes
```kotlin
@Composable
fun SearchField() {
    var query by rememberSaveable { mutableStateOf("") }
    
    TextField(
        value = query,
        onValueChange = { query = it },
        label = { Text("Search") }
    )
}
```

#### 3. **ViewModel State** - Business logic state
```kotlin
class RideBookingViewModel : ViewModel() {
    private val _uiState = MutableStateFlow(RideBookingUiState())
    val uiState = _uiState.asStateFlow()
    
    fun bookRide(destination: String) {
        viewModelScope.launch {
            _uiState.value = _uiState.value.copy(isLoading = true)
            // Business logic...
        }
    }
}

@Composable
fun RideBookingScreen(viewModel: RideBookingViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsState()
    
    // UI based on uiState
}
```

#### 4. **State Hoisting** - Shared state management
```kotlin
@Composable
fun StatefulCounter() {
    var count by remember { mutableStateOf(0) }
    StatelessCounter(count = count, onIncrement = { count++ })
}

@Composable
fun StatelessCounter(count: Int, onIncrement: () -> Unit) {
    Button(onClick = onIncrement) {
        Text("Count: $count")
    }
}
```

### Q: How do you handle complex state updates and side effects in Compose?

**Answer:**

#### Complex State with Data Classes
```kotlin
data class RideBookingState(
    val pickup: String = "",
    val destination: String = "",
    val selectedRideType: RideType = RideType.GO,
    val isLoading: Boolean = false,
    val estimatedFare: Double? = null,
    val error: String? = null
)

@Composable
fun RideBookingScreen() {
    var state by remember { mutableStateOf(RideBookingState()) }
    
    // Update specific properties
    fun updateDestination(destination: String) {
        state = state.copy(destination = destination)
    }
    
    fun setLoading(loading: Boolean) {
        state = state.copy(isLoading = loading)
    }
}
```

#### Side Effects with LaunchedEffect
```kotlin
@Composable
fun LocationTracker(rideId: String) {
    var location by remember { mutableStateOf<Location?>(null) }
    
    // Side effect that runs when rideId changes
    LaunchedEffect(rideId) {
        locationService.trackLocation(rideId).collect { newLocation ->
            location = newLocation
        }
    }
    
    location?.let {
        MapView(location = it)
    }
}
```

#### DisposableEffect for Cleanup
```kotlin
@Composable
fun RideTrackingScreen(rideId: String) {
    DisposableEffect(rideId) {
        val listener = object : LocationListener {
            override fun onLocationChanged(location: Location) {
                // Handle location updates
            }
        }
        
        locationManager.requestLocationUpdates(listener)
        
        onDispose {
            locationManager.removeUpdates(listener)
        }
    }
}
```

## 3. Performance Optimization

### Q: How do you optimize Compose performance and prevent unnecessary recompositions?

**Answer:**

#### 1. **Stable Parameters**
```kotlin
// Unstable - will always recompose
@Composable
fun UserCard(user: User, onClick: () -> Unit) {
    // onClick lambda is unstable
}

// Stable - can skip recomposition
@Composable
fun UserCard(
    user: User,
    onClick: () -> Unit,
    modifier: Modifier = Modifier
) {
    // Use remember to stabilize lambda
    val stableClick = remember { onClick }
    
    Card(
        modifier = modifier.clickable { stableClick() }
    ) {
        Text(user.name)
    }
}
```

#### 2. **Stable Collections**
```kotlin
// Unstable - List is mutable
@Composable
fun RidesList(rides: List<Ride>) {
    LazyColumn {
        items(rides) { ride ->
            RideItem(ride = ride)
        }
    }
}

// Stable - Use ImmutableList
@Composable
fun OptimizedRidesList(rides: ImmutableList<Ride>) {
    LazyColumn {
        items(rides) { ride ->
            RideItem(ride = ride)
        }
    }
}

// Or use keys for better performance
@Composable
fun RidesListWithKeys(rides: List<Ride>) {
    LazyColumn {
        items(rides, key = { it.id }) { ride ->
            RideItem(ride = ride)
        }
    }
}
```

#### 3. **Derivation and Calculations**
```kotlin
@Composable
fun RideBookingScreen(rides: List<Ride>) {
    // Expensive calculation - recalculates on every recomposition
    val totalFare = rides.sumOf { it.fare }
    
    // Optimized - only recalculates when rides change
    val optimizedTotalFare = remember(rides) {
        rides.sumOf { it.fare }
    }
    
    // Even better - use derivedStateOf for reactive calculations
    val reactiveTotalFare by remember {
        derivedStateOf { rides.sumOf { it.fare } }
    }
}
```

#### 4. **Composition Local for Deep Hierarchies**
```kotlin
val LocalTheme = compositionLocalOf<Theme> { error("No theme provided") }

@Composable
fun App() {
    CompositionLocalProvider(LocalTheme provides DarkTheme) {
        MainScreen()
    }
}

@Composable
fun DeepNestedComponent() {
    val theme = LocalTheme.current
    // Use theme without prop drilling
}
```

### Q: Explain LazyColumn/LazyRow optimization techniques.

**Answer:**

#### 1. **Using Keys for Item Identity**
```kotlin
@Composable
fun RideHistoryList(rides: List<Ride>) {
    LazyColumn {
        items(
            items = rides,
            key = { ride -> ride.id } // Stable identifier
        ) { ride ->
            RideHistoryItem(
                ride = ride,
                modifier = Modifier.animateItemPlacement() // Smooth animations
            )
        }
    }
}
```

#### 2. **Content Types for ViewHolder Reuse**
```kotlin
@Composable
fun MixedContentList(items: List<ListItem>) {
    LazyColumn {
        items(
            items = items,
            key = { it.id },
            contentType = { item ->
                when (item) {
                    is RideItem -> "ride"
                    is AdItem -> "ad"
                    is HeaderItem -> "header"
                    else -> "default"
                }
            }
        ) { item ->
            when (item) {
                is RideItem -> RideCard(item)
                is AdItem -> AdBanner(item)
                is HeaderItem -> SectionHeader(item)
            }
        }
    }
}
```

#### 3. **Prefetch and Content Padding**
```kotlin
@Composable
fun OptimizedRidesList(rides: List<Ride>) {
    val listState = rememberLazyListState()
    
    LazyColumn(
        state = listState,
        contentPadding = PaddingValues(16.dp), // Better than wrapping in padding
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        items(rides, key = { it.id }) { ride ->
            RideItem(ride = ride)
        }
    }
}
```

#### 4. **Custom Layout for Complex Items**
```kotlin
@Composable
fun RideItem(ride: Ride) {
    Layout(
        content = {
            Text(ride.destination)
            Text(ride.fare.toString())
            AsyncImage(
                model = ride.driverPhoto,
                contentDescription = null
            )
        }
    ) { measurables, constraints ->
        // Custom measurement and placement logic
        val textPlaceable = measurables[0].measure(constraints)
        val farePlaceable = measurables[1].measure(constraints)
        val imagePlaceable = measurables[2].measure(
            constraints.copy(maxWidth = 100.dp.roundToPx())
        )
        
        val height = maxOf(textPlaceable.height, imagePlaceable.height)
        
        layout(constraints.maxWidth, height) {
            imagePlaceable.place(0, 0)
            textPlaceable.place(imagePlaceable.width + 16.dp.roundToPx(), 0)
            farePlaceable.place(
                constraints.maxWidth - farePlaceable.width,
                (height - farePlaceable.height) / 2
            )
        }
    }
}
```

## 4. Architecture & Patterns

### Q: How do you implement MVVM architecture with Compose?

**Answer:**

#### ViewModel Layer
```kotlin
@HiltViewModel
class RideBookingViewModel @Inject constructor(
    private val rideRepository: RideRepository,
    private val locationService: LocationService,
    private val fareCalculator: FareCalculator
) : ViewModel() {
    
    private val _uiState = MutableStateFlow(RideBookingUiState())
    val uiState = _uiState.asStateFlow()
    
    fun updateDestination(destination: String) {
        _uiState.value = _uiState.value.copy(destination = destination)
        calculateFare()
    }
    
    fun bookRide() {
        viewModelScope.launch {
            try {
                _uiState.value = _uiState.value.copy(isLoading = true)
                
                val currentLocation = locationService.getCurrentLocation()
                val ride = rideRepository.bookRide(
                    pickup = currentLocation,
                    destination = _uiState.value.destination,
                    rideType = _uiState.value.selectedRideType
                )
                
                _uiState.value = _uiState.value.copy(
                    isLoading = false,
                    bookedRide = ride
                )
            } catch (e: Exception) {
                _uiState.value = _uiState.value.copy(
                    isLoading = false,
                    error = e.message
                )
            }
        }
    }
    
    private fun calculateFare() {
        val state = _uiState.value
        if (state.pickup.isNotEmpty() && state.destination.isNotEmpty()) {
            viewModelScope.launch {
                val fare = fareCalculator.calculate(
                    pickup = state.pickup,
                    destination = state.destination,
                    rideType = state.selectedRideType
                )
                _uiState.value = _uiState.value.copy(estimatedFare = fare)
            }
        }
    }
}

data class RideBookingUiState(
    val pickup: String = "",
    val destination: String = "",
    val selectedRideType: RideType = RideType.GO,
    val estimatedFare: Fare? = null,
    val isLoading: Boolean = false,
    val bookedRide: Ride? = null,
    val error: String? = null
)
```

#### UI Layer
```kotlin
@Composable
fun RideBookingScreen(
    viewModel: RideBookingViewModel = hiltViewModel(),
    onRideBooked: (Ride) -> Unit
) {
    val uiState by viewModel.uiState.collectAsState()
    
    // Handle one-time events
    LaunchedEffect(uiState.bookedRide) {
        uiState.bookedRide?.let { ride ->
            onRideBooked(ride)
        }
    }
    
    RideBookingContent(
        uiState = uiState,
        onDestinationChange = viewModel::updateDestination,
        onRideTypeSelected = viewModel::updateRideType,
        onBookRide = viewModel::bookRide
    )
}

@Composable
private fun RideBookingContent(
    uiState: RideBookingUiState,
    onDestinationChange: (String) -> Unit,
    onRideTypeSelected: (RideType) -> Unit,
    onBookRide: () -> Unit
) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp)
    ) {
        // Destination input
        OutlinedTextField(
            value = uiState.destination,
            onValueChange = onDestinationChange,
            label = { Text("Where to?") },
            modifier = Modifier.fillMaxWidth()
        )
        
        Spacer(modifier = Modifier.height(16.dp))
        
        // Ride type selection
        RideTypeSelector(
            selectedType = uiState.selectedRideType,
            onTypeSelected = onRideTypeSelected
        )
        
        // Fare estimate
        uiState.estimatedFare?.let { fare ->
            FareEstimateCard(fare = fare)
        }
        
        Spacer(modifier = Modifier.weight(1f))
        
        // Book ride button
        Button(
            onClick = onBookRide,
            enabled = !uiState.isLoading && uiState.destination.isNotEmpty(),
            modifier = Modifier.fillMaxWidth()
        ) {
            if (uiState.isLoading) {
                CircularProgressIndicator(
                    modifier = Modifier.size(16.dp),
                    color = MaterialTheme.colors.onPrimary
                )
            } else {
                Text("Book Ride")
            }
        }
        
        // Error handling
        uiState.error?.let { error ->
            Text(
                text = error,
                color = MaterialTheme.colors.error,
                modifier = Modifier.padding(top = 8.dp)
            )
        }
    }
}
```

### Q: How do you handle navigation in Compose applications?

**Answer:**

#### Navigation Setup
```kotlin
@Composable
fun CareerApp() {
    val navController = rememberNavController()
    
    NavHost(
        navController = navController,
        startDestination = "home"
    ) {
        composable("home") {
            HomeScreen(
                onBookRide = {
                    navController.navigate("ride_booking")
                }
            )
        }
        
        composable("ride_booking") {
            RideBookingScreen(
                onRideBooked = { ride ->
                    navController.navigate("ride_tracking/${ride.id}")
                },
                onBack = {
                    navController.popBackStack()
                }
            )
        }
        
        composable(
            route = "ride_tracking/{rideId}",
            arguments = listOf(
                navArgument("rideId") {
                    type = NavType.StringType
                }
            )
        ) { backStackEntry ->
            val rideId = backStackEntry.arguments?.getString("rideId") ?: ""
            RideTrackingScreen(
                rideId = rideId,
                onRideComplete = {
                    navController.navigate("home") {
                        popUpTo("home") { inclusive = false }
                    }
                }
            )
        }
    }
}
```

#### Type-Safe Navigation
```kotlin
// Define destinations
sealed class Screen(val route: String) {
    object Home : Screen("home")
    object RideBooking : Screen("ride_booking")
    data class RideTracking(val rideId: String) : Screen("ride_tracking/$rideId")
}

// Navigation extensions
fun NavController.navigateToRideTracking(rideId: String) {
    navigate(Screen.RideTracking(rideId).route)
}

// Usage
@Composable
fun RideBookingScreen(navController: NavController) {
    // ... other code
    
    Button(
        onClick = {
            navController.navigateToRideTracking(bookedRide.id)
        }
    ) {
        Text("Track Ride")
    }
}
```

#### Bottom Navigation
```kotlin
@Composable
fun MainScreen() {
    val navController = rememberNavController()
    val currentRoute by navController.currentBackStackEntryAsState()
    
    Scaffold(
        bottomBar = {
            BottomNavigation {
                bottomNavItems.forEach { screen ->
                    BottomNavigationItem(
                        selected = currentRoute?.destination?.route == screen.route,
                        onClick = {
                            navController.navigate(screen.route) {
                                popUpTo(navController.graph.startDestinationId)
                                launchSingleTop = true
                            }
                        },
                        icon = { Icon(screen.icon, contentDescription = null) },
                        label = { Text(screen.title) }
                    )
                }
            }
        }
    ) { paddingValues ->
        NavHost(
            navController = navController,
            startDestination = "home",
            modifier = Modifier.padding(paddingValues)
        ) {
            // Define composables
        }
    }
}
```

## 5. Testing in Compose

### Q: How do you test Compose UI components?

**Answer:**

#### Basic UI Testing
```kotlin
@RunWith(AndroidJUnit4::class)
class RideBookingScreenTest {
    
    @get:Rule
    val composeTestRule = createComposeRule()
    
    @Test
    fun destinationInput_enablesBookButton() {
        // Given
        composeTestRule.setContent {
            RideBookingScreen(
                uiState = RideBookingUiState(),
                onDestinationChange = {},
                onBookRide = {}
            )
        }
        
        // When - Enter destination
        composeTestRule
            .onNodeWithText("Where to?")
            .performTextInput("Dubai Mall")
        
        // Then - Book button should be enabled
        composeTestRule
            .onNodeWithText("Book Ride")
            .assertIsEnabled()
    }
    
    @Test
    fun loadingState_showsProgressIndicator() {
        // Given
        val loadingState = RideBookingUiState(
            isLoading = true,
            destination = "Business Bay"
        )
        
        // When
        composeTestRule.setContent {
            RideBookingScreen(
                uiState = loadingState,
                onDestinationChange = {},
                onBookRide = {}
            )
        }
        
        // Then
        composeTestRule
            .onNodeWithContentDescription("Loading")
            .assertIsDisplayed()
        
        composeTestRule
            .onNodeWithText("Book Ride")
            .assertIsNotEnabled()
    }
}
```

#### Testing Lists
```kotlin
@Test
fun ridesList_displaysAllRides() {
    val rides = listOf(
        Ride("1", "Dubai Mall", RideStatus.COMPLETED),
        Ride("2", "Business Bay", RideStatus.CANCELLED),
        Ride("3", "JBR", RideStatus.COMPLETED)
    )
    
    composeTestRule.setContent {
        RideHistoryScreen(rides = rides)
    }
    
    // Verify all rides are displayed
    rides.forEach { ride ->
        composeTestRule
            .onNodeWithText(ride.destination)
            .assertIsDisplayed()
    }
}
```

#### Testing User Interactions
```kotlin
@Test
fun rideTypeSelection_updatesSelectedType() {
    var selectedType = RideType.GO
    
    composeTestRule.setContent {
        RideTypeSelector(
            selectedType = selectedType,
            onTypeSelected = { selectedType = it }
        )
    }
    
    // Select different ride type
    composeTestRule
        .onNodeWithText("Bike")
        .performClick()
    
    assertEquals(RideType.BIKE, selectedType)
}
```

#### Testing with ViewModels
```kotlin
@Test
fun bookRide_callsViewModelMethod() {
    val viewModel = mockk<RideBookingViewModel>(relaxed = true)
    every { viewModel.uiState } returns MutableStateFlow(RideBookingUiState()).asStateFlow()
    
    composeTestRule.setContent {
        RideBookingScreen(viewModel = viewModel)
    }
    
    // Enter destination and book ride
    composeTestRule
        .onNodeWithText("Where to?")
        .performTextInput("Dubai Mall")
    
    composeTestRule
        .onNodeWithText("Book Ride")
        .performClick()
    
    verify { viewModel.bookRide() }
}
```

## 6. Advanced Topics

### Q: How do you implement custom layouts and animations in Compose?

**Answer:**

#### Custom Layout
```kotlin
@Composable
fun RideCardLayout(
    modifier: Modifier = Modifier,
    content: @Composable () -> Unit
) {
    Layout(
        modifier = modifier,
        content = content
    ) { measurables, constraints ->
        require(measurables.size >= 3) { "RideCardLayout requires at least 3 children" }
        
        val imageConstraints = constraints.copy(
            maxWidth = 80.dp.roundToPx(),
            maxHeight = 80.dp.roundToPx()
        )
        
        // Measure children
        val imagePlaceable = measurables[0].measure(imageConstraints)
        val titlePlaceable = measurables[1].measure(
            constraints.copy(maxWidth = constraints.maxWidth - imagePlaceable.width - 16.dp.roundToPx())
        )
        val subtitlePlaceable = measurables[2].measure(
            constraints.copy(maxWidth = constraints.maxWidth - imagePlaceable.width - 16.dp.roundToPx())
        )
        
        val totalHeight = maxOf(
            imagePlaceable.height,
            titlePlaceable.height + subtitlePlaceable.height + 8.dp.roundToPx()
        )
        
        layout(constraints.maxWidth, totalHeight) {
            // Place image on left
            imagePlaceable.place(0, 0)
            
            // Place title and subtitle on right
            val textStartX = imagePlaceable.width + 16.dp.roundToPx()
            titlePlaceable.place(textStartX, 0)
            subtitlePlaceable.place(
                textStartX, 
                titlePlaceable.height + 8.dp.roundToPx()
            )
        }
    }
}
```

#### Animations
```kotlin
@Composable
fun AnimatedRideStatusCard(rideStatus: RideStatus) {
    val animatedColor by animateColorAsState(
        targetValue = when (rideStatus) {
            RideStatus.REQUESTED -> Color.Orange
            RideStatus.DRIVER_ASSIGNED -> Color.Blue
            RideStatus.PICKUP -> Color.Green
            RideStatus.COMPLETED -> Color.Gray
        },
        animationSpec = tween(durationMillis = 300)
    )
    
    val scale by animateFloatAsState(
        targetValue = if (rideStatus == RideStatus.PICKUP) 1.1f else 1f,
        animationSpec = spring(
            dampingRatio = Spring.DampingRatioMediumBouncy,
            stiffness = Spring.StiffnessLow
        )
    )
    
    Card(
        backgroundColor = animatedColor,
        modifier = Modifier
            .scale(scale)
            .padding(8.dp)
    ) {
        Text(
            text = rideStatus.name,
            modifier = Modifier.padding(16.dp)
        )
    }
}
```

#### Transition Animations
```kotlin
@Composable
fun RideBookingFlow() {
    var currentStep by remember { mutableStateOf(BookingStep.DESTINATION) }
    
    AnimatedContent(
        targetState = currentStep,
        transitionSpec = {
            slideInHorizontally { width -> width } + fadeIn() with
            slideOutHorizontally { width -> -width } + fadeOut()
        }
    ) { step ->
        when (step) {
            BookingStep.DESTINATION -> DestinationScreen(
                onNext = { currentStep = BookingStep.RIDE_TYPE }
            )
            BookingStep.RIDE_TYPE -> RideTypeScreen(
                onNext = { currentStep = BookingStep.CONFIRMATION }
            )
            BookingStep.CONFIRMATION -> ConfirmationScreen()
        }
    }
}
```

### Q: How do you handle themes and styling in Compose?

**Answer:**

#### Custom Theme Implementation
```kotlin
// Define colors
private val DarkColorPalette = darkColors(
    primary = Color(0xFF00C853),      // Careem green
    primaryVariant = Color(0xFF00A843),
    secondary = Color(0xFFFFC107),     // Careem yellow
    background = Color(0xFF121212),
    surface = Color(0xFF1E1E1E),
    onPrimary = Color.White,
    onSecondary = Color.Black,
    onBackground = Color.White,
    onSurface = Color.White
)

private val LightColorPalette = lightColors(
    primary = Color(0xFF00C853),
    primaryVariant = Color(0xFF00A843),
    secondary = Color(0xFFFFC107),
    background = Color.White,
    surface = Color.White,
    onPrimary = Color.White,
    onSecondary = Color.Black,
    onBackground = Color.Black,
    onSurface = Color.Black
)

// Custom typography
val CareemTypography = Typography(
    h1 = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Bold,
        fontSize = 28.sp,
        lineHeight = 32.sp
    ),
    h2 = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.SemiBold,
        fontSize = 24.sp,
        lineHeight = 28.sp
    ),
    body1 = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 16.sp,
        lineHeight = 20.sp
    )
)

// Theme composable
@Composable
fun CareemTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit
) {
    val colors = if (darkTheme) {
        DarkColorPalette
    } else {
        LightColorPalette
    }
    
    MaterialTheme(
        colors = colors,
        typography = CareemTypography,
        shapes = Shapes(
            small = RoundedCornerShape(8.dp),
            medium = RoundedCornerShape(12.dp),
            large = RoundedCornerShape(16.dp)
        ),
        content = content
    )
}

// Custom theme extensions
object CareemTheme {
    val colors: Colors
        @Composable
        get() = MaterialTheme.colors
    
    val typography: Typography
        @Composable
        get() = MaterialTheme.typography
    
    val shapes: Shapes
        @Composable
        get() = MaterialTheme.shapes
}

// Usage
@Composable
fun RideCard(ride: Ride) {
    Card(
        shape = CareemTheme.shapes.medium,
        backgroundColor = CareemTheme.colors.surface,
        elevation = 4.dp
    ) {
        Column(modifier = Modifier.padding(16.dp)) {
            Text(
                text = ride.destination,
                style = CareemTheme.typography.h2,
                color = CareemTheme.colors.onSurface
            )
            Text(
                text = "AED ${ride.fare}",
                style = CareemTheme.typography.body1,
                color = CareemTheme.colors.primary
            )
        }
    }
}
```

#### Custom Composition Locals
```kotlin
// Custom theme properties
data class CareemColors(
    val success: Color,
    val warning: Color,
    val info: Color,
    val rideGo: Color,
    val rideBike: Color,
    val ridePlus: Color
)

private val LocalCareemColors = compositionLocalOf {
    CareemColors(
        success = Color.Green,
        warning = Color.Orange,
        info = Color.Blue,
        rideGo = Color(0xFF00C853),
        rideBike = Color(0xFF2196F3),
        ridePlus = Color(0xFF9C27B0)
    )
}

@Composable
fun CareemTheme(
    colors: CareemColors = CareemColors(
        success = Color(0xFF4CAF50),
        warning = Color(0xFFFF9800),
        info = Color(0xFF2196F3),
        rideGo = Color(0xFF00C853),
        rideBike = Color(0xFF03A9F4),
        ridePlus = Color(0xFF673AB7)
    ),
    content: @Composable () -> Unit
) {
    CompositionLocalProvider(
        LocalCareemColors provides colors
    ) {
        MaterialTheme(content = content)
    }
}

// Access custom colors
@Composable
fun RideTypeButton(rideType: RideType, onClick: () -> Unit) {
    val careemColors = LocalCareemColors.current
    
    val backgroundColor = when (rideType) {
        RideType.GO -> careemColors.rideGo
        RideType.BIKE -> careemColors.rideBike
        RideType.PLUS -> careemColors.ridePlus
    }
    
    Button(
        onClick = onClick,
        colors = ButtonDefaults.buttonColors(backgroundColor = backgroundColor)
    ) {
        Text(rideType.name)
    }
}
```

### Q: How do you handle complex UI state and loading states in Compose?

**Answer:**

#### Comprehensive State Management
```kotlin
sealed class UiState<out T> {
    object Loading : UiState<Nothing>()
    data class Success<T>(val data: T) : UiState<T>()
    data class Error(val exception: Throwable) : UiState<Nothing>()
}

// Usage in ViewModel
@HiltViewModel
class RideHistoryViewModel @Inject constructor(
    private val rideRepository: RideRepository
) : ViewModel() {
    
    private val _ridesState = MutableStateFlow<UiState<List<Ride>>>(UiState.Loading)
    val ridesState = _ridesState.asStateFlow()
    
    init {
        loadRides()
    }
    
    private fun loadRides() {
        viewModelScope.launch {
            try {
                _ridesState.value = UiState.Loading
                val rides = rideRepository.getUserRides()
                _ridesState.value = UiState.Success(rides)
            } catch (e: Exception) {
                _ridesState.value = UiState.Error(e)
            }
        }
    }
    
    fun retry() {
        loadRides()
    }
}

// UI with different states
@Composable
fun RideHistoryScreen(viewModel: RideHistoryViewModel = hiltViewModel()) {
    val ridesState by viewModel.ridesState.collectAsState()
    
    when (ridesState) {
        is UiState.Loading -> {
            LoadingScreen()
        }
        is UiState.Success -> {
            RideHistoryList(rides = ridesState.data)
        }
        is UiState.Error -> {
            ErrorScreen(
                error = ridesState.exception,
                onRetry = viewModel::retry
            )
        }
    }
}

@Composable
private fun LoadingScreen() {
    Box(
        modifier = Modifier.fillMaxSize(),
        contentAlignment = Alignment.Center
    ) {
        Column(horizontalAlignment = Alignment.CenterHorizontally) {
            CircularProgressIndicator(
                color = MaterialTheme.colors.primary
            )
            Spacer(modifier = Modifier.height(16.dp))
            Text("Loading your rides...")
        }
    }
}

@Composable
private fun ErrorScreen(error: Throwable, onRetry: () -> Unit) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(32.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Icon(
            imageVector = Icons.Default.Error,
            contentDescription = null,
            tint = MaterialTheme.colors.error,
            modifier = Modifier.size(64.dp)
        )
        
        Spacer(modifier = Modifier.height(16.dp))
        
        Text(
            text = "Something went wrong",
            style = MaterialTheme.typography.h6
        )
        
        Text(
            text = error.message ?: "Unknown error occurred",
            style = MaterialTheme.typography.body2,
            color = MaterialTheme.colors.onSurface.copy(alpha = 0.7f),
            textAlign = TextAlign.Center
        )
        
        Spacer(modifier = Modifier.height(24.dp))
        
        Button(onClick = onRetry) {
            Text("Try Again")
        }
    }
}
```

#### Pagination and Infinite Scroll
```kotlin
@HiltViewModel
class RideHistoryViewModel @Inject constructor(
    private val rideRepository: RideRepository
) : ViewModel() {
    
    private val _rides = MutableStateFlow<List<Ride>>(emptyList())
    val rides = _rides.asStateFlow()
    
    private val _isLoading = MutableStateFlow(false)
    val isLoading = _isLoading.asStateFlow()
    
    private val _hasMoreData = MutableStateFlow(true)
    val hasMoreData = _hasMoreData.asStateFlow()
    
    private var currentPage = 0
    private val pageSize = 20
    
    init {
        loadNextPage()
    }
    
    fun loadNextPage() {
        if (_isLoading.value || !_hasMoreData.value) return
        
        viewModelScope.launch {
            try {
                _isLoading.value = true
                
                val newRides = rideRepository.getRides(
                    page = currentPage,
                    pageSize = pageSize
                )
                
                if (newRides.isEmpty()) {
                    _hasMoreData.value = false
                } else {
                    _rides.value = _rides.value + newRides
                    currentPage++
                }
            } catch (e: Exception) {
                // Handle error
            } finally {
                _isLoading.value = false
            }
        }
    }
}

@Composable
fun PaginatedRidesList(viewModel: RideHistoryViewModel = hiltViewModel()) {
    val rides by viewModel.rides.collectAsState()
    val isLoading by viewModel.isLoading.collectAsState()
    val hasMoreData by viewModel.hasMoreData.collectAsState()
    
    val listState = rememberLazyListState()
    
    // Load more when reaching end
    LaunchedEffect(listState) {
        snapshotFlow { listState.layoutInfo.visibleItemsInfo }
            .collect { visibleItems ->
                val totalItems = rides.size
                val lastVisibleItem = visibleItems.lastOrNull()?.index ?: 0
                
                if (lastVisibleItem >= totalItems - 3 && hasMoreData && !isLoading) {
                    viewModel.loadNextPage()
                }
            }
    }
    
    LazyColumn(state = listState) {
        items(rides, key = { it.id }) { ride ->
            RideHistoryItem(ride = ride)
        }
        
        if (isLoading) {
            item {
                Box(
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(16.dp),
                    contentAlignment = Alignment.Center
                ) {
                    CircularProgressIndicator()
                }
            }
        }
    }
}
```

## 7. Interoperability and Migration

### Q: How do you integrate Compose with existing View-based code?

**Answer:**

#### Using Compose in Traditional Views
```kotlin
// In XML layout
<androidx.compose.ui.platform.ComposeView
    android:id="@+id/compose_view"
    android:layout_width="match_parent"
    android:layout_height="wrap_content" />

// In Fragment/Activity
class RideDetailsFragment : Fragment() {
    
    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View {
        return ComposeView(requireContext()).apply {
            setContent {
                CareemTheme {
                    RideDetailsScreen(rideId = args.rideId)
                }
            }
        }
    }
}

// Mixed content
class MixedContentActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_mixed)
        
        val composeView = findViewById<ComposeView>(R.id.compose_section)
        composeView.setContent {
            CareemTheme {
                RideBookingSection(
                    onRideBooked = { ride ->
                        // Interact with traditional views
                        updateTraditionalViews(ride)
                    }
                )
            }
        }
    }
}
```

#### Using Views in Compose
```kotlin
@Composable
fun MapScreen(location: Location) {
    AndroidView(
        factory = { context ->
            MapView(context).apply {
                // Initialize map
                onCreate(null)
                getMapAsync { googleMap ->
                    // Setup map
                }
            }
        },
        update = { mapView ->
            // Update map when location changes
            mapView.getMapAsync { googleMap ->
                googleMap.moveCamera(
                    CameraUpdateFactory.newLatLngZoom(
                        LatLng(location.latitude, location.longitude),
                        15f
                    )
                )
            }
        },
        modifier = Modifier.fillMaxSize()
    )
}

// Custom View integration
@Composable
fun CustomChartView(data: ChartData) {
    AndroidView(
        factory = { context ->
            CustomChartView(context).apply {
                layoutParams = ViewGroup.LayoutParams(
                    ViewGroup.LayoutParams.MATCH_PARENT,
                    ViewGroup.LayoutParams.WRAP_CONTENT
                )
            }
        },
        update = { chartView ->
            chartView.updateData(data)
        }
    )
}
```

#### Gradual Migration Strategy
```kotlin
// Step 1: Start with leaf components
@Composable
fun RideCard(ride: Ride) {
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .padding(horizontal = 16.dp, vertical = 8.dp)
    ) {
        // Compose implementation
    }
}

// Step 2: Migrate screens gradually
@Composable
fun RideHistoryScreen() {
    LazyColumn {
        items(rides) { ride ->
            RideCard(ride = ride) // New Compose component
        }
    }
}

// Step 3: Eventually migrate entire flows
@Composable
fun RideBookingFlow() {
    val navController = rememberNavController()
    // Full Compose navigation
}
```

## 8. Common Pitfalls and Best Practices

### Q: What are common mistakes developers make when starting with Compose?

**Answer:**

#### 1. **Recomposition Performance Issues**
```kotlin
// ❌ Bad - Unstable parameters cause unnecessary recomposition
@Composable
fun UserList(users: List<User>, onClick: (User) -> Unit) {
    LazyColumn {
        items(users) { user ->
            UserCard(
                user = user,
                onClick = { onClick(user) } // New lambda on every recomposition
            )
        }
    }
}

// ✅ Good - Stable parameters with keys
@Composable
fun UserList(
    users: List<User>,
    onClick: (User) -> Unit,
    modifier: Modifier = Modifier
) {
    LazyColumn(modifier = modifier) {
        items(
            items = users,
            key = { user -> user.id } // Stable key
        ) { user ->
            UserCard(
                user = user,
                onClick = remember { { onClick(user) } } // Stable lambda
            )
        }
    }
}
```

#### 2. **Incorrect State Management**
```kotlin
// ❌ Bad - Mutating state directly
@Composable
fun Counter() {
    var count = 0 // This won't trigger recomposition
    
    Button(onClick = { count++ }) {
        Text("Count: $count")
    }
}

// ✅ Good - Using remember and mutableStateOf
@Composable
fun Counter() {
    var count by remember { mutableStateOf(0) }
    
    Button(onClick = { count++ }) {
        Text("Count: $count")
    }
}
```

#### 3. **Side Effects Misuse**
```kotlin
// ❌ Bad - Side effect in composition
@Composable
fun UserProfile(userId: String) {
    var user by remember { mutableStateOf<User?>(null) }
    
    // This runs on every recomposition!
    viewModelScope.launch {
        user = userRepository.getUser(userId)
    }
    
    user?.let { UserCard(it) }
}

// ✅ Good - Using LaunchedEffect
@Composable
fun UserProfile(userId: String) {
    var user by remember { mutableStateOf<User?>(null) }
    
    LaunchedEffect(userId) {
        user = userRepository.getUser(userId)
    }
    
    user?.let { UserCard(it) }
}
```

#### 4. **Memory Leaks with Lifecycle**
```kotlin
// ❌ Bad - Not handling lifecycle properly
@Composable
fun LocationTracker() {
    DisposableEffect(Unit) {
        locationManager.startLocationUpdates()
        
        onDispose {
            // Forgot to stop location updates - memory leak!
        }
    }
}

// ✅ Good - Proper cleanup
@Composable
fun LocationTracker() {
    DisposableEffect(Unit) {
        val callback = object : LocationCallback() {
            override fun onLocationResult(result: LocationResult) {
                // Handle location
            }
        }
        
        locationManager.requestLocationUpdates(callback)
        
        onDispose {
            locationManager.removeLocationUpdates(callback)
        }
    }
}
```

### Q: What are the best practices for organizing Compose code?

**Answer:**

#### Project Structure
```
app/
├── src/main/java/com/careem/
│   ├── ui/
│   │   ├── theme/
│   │   │   ├── Color.kt
│   │   │   ├── Theme.kt
│   │   │   ├── Type.kt
│   │   │   └── Shape.kt
│   │   ├── components/
│   │   │   ├── buttons/
│   │   │   ├── cards/
│   │   │   └── inputs/
│   │   ├── screens/
│   │   │   ├── home/
│   │   │   ├── booking/
│   │   │   └── profile/
│   │   └── navigation/
│   ├── viewmodel/
│   ├── data/
│   └── di/
```

#### Component Organization
```kotlin
// 1. Screen-level composables
@Composable
fun RideBookingScreen(
    viewModel: RideBookingViewModel = hiltViewModel()
) {
    val uiState by viewModel.uiState.collectAsState()
    
    RideBookingContent(
        uiState = uiState,
        onEvent = viewModel::handleEvent
    )
}

// 2. Content composables (stateless)
@Composable
private fun RideBookingContent(
    uiState: RideBookingUiState,
    onEvent: (RideBookingEvent) -> Unit
) {
    Column {
        // UI implementation
    }
}

// 3. Reusable components
@Composable
fun RideCard(
    ride: Ride,
    onClick: () -> Unit,
    modifier: Modifier = Modifier
) {
    // Component implementation
}

// 4. Preview functions
@Preview
@Composable
private fun RideBookingScreenPreview() {
    CareemTheme {
        RideBookingContent(
            uiState = RideBookingUiState(),
            onEvent = {}
        )
    }
}
```

This comprehensive guide covers the most important Compose interview topics for a senior Android engineer position. Make sure to practice writing actual code and understand the underlying concepts rather than just memorizing answers.
