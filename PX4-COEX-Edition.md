Патчи COEX к PX4
====

Взаимодействие с зарядной станцией
----

Waypoint `MAV_CMD_USER_1` — отправить команду (`MAV_CMD_DO_SET_MODE`) зарядной станции.

* param1 — ID (MAVLink) зарядной станции (`target_system`).
* param2 — команда (0: открыть, 1: закрыть).

`target_component` для команд устанавливается равным 1 (`MAV_COMP_ID_AUTOPILOT1`).