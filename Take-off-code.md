"""
import olympe
import os
from olympe.messages.ardrone3.Piloting import TakeOff, moveBy, Landing
from olympe.messages.ardrone3.PilotingState import FlyingStateChanged
from olympe.messages.skyctrl.CoPiloting import setPilotingSource


DRONE_IP = os.environ.get("DRONE_IP", "10.202.0.1")

def test_moveby2():
    # drone = olympe.Drone(DRONE_IP)
    # drone.connect()
    
    skyctrl = olympe.SkyController("192.168.53.1")
    skyctrl.connect()
    skyctrl(setPilotingSource(source="Controller")).wait()
    
    assert skyctrl(
        TakeOff()
        >> FlyingStateChanged(state="hovering", _timeout=10)
    ).wait().success()
    assert skyctrl(
        moveBy(2, 0, 0, 0)
        >> FlyingStateChanged(state="hovering", _timeout=10)
    ).wait().success()

    assert skyctrl(Landing()).wait().success()
    # drone.disconnect()
    skyctrl.disconnect()


if __name__ == "__main__":
    test_moveby2()
"""