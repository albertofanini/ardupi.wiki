## Example

Create a new project on your favourite IDE and add ArduPi as external library. At the moment I'm not providing a release jar, so you have to build it or use Eclipse as IDE and add ArduPi to your dependencies.

```java

// create new bus object on address 1
Bus bus = new Bus(Bus.BUS_1);
// create new node (e.g. a new arduino) on address 4
final Node node = new Node(0x04);
// adding node to bus
bus.addNode(node);

// adding sensors
// id (unique), type, pins (int or int[])
node.addSensor(10, Sensor.RC522, new int[]{10,9});
node.addSensor(11, Sensor.GENERIC_RELAY_MODULE, 5);
node.addSensor(12, Sensor.VOLTMETER, 1);
node.addSensor(15, Sensor.ACTIVE_BUZZER, 4);

// add new listener (called when a new card is read)
node.getSensor(10).addValueChangeListener(new ValueChangeListener() {
	@Override
	public void onValueChangeListener() {
		String cardId = ((Rfid) (node.getSensor(10))).getCardId();
		// 2 fast beeps
		if (cardId.equals("b38573ae"))
			node.getSensor(15).setValues(new String[] {""+2,""+Buzzer.FAST});
	}
});

// start i2c message polling
bus.startCommunication();

```