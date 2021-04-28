# Methods
* `MapBroadcast` Broadcast(string message, ushort duration, bool instant = false)
* `void` ClearBroadcasts()
* `void` ContainSCP106(ReferenceHub executor)
* `void` Explode(global::UnityEngine.Vector3 position, GrenadeType grenadeType = GrenadeType.Grenade, Player player = null)
* `global::UnityEngine.Vector3` GetRandomSpawnPoint(RoleType roleType)
* `void` PlaceBlood(global::UnityEngine.Vector3 position, int type, float size)
* `void` PlayAmbientSound(int id)
* `void` PlayCIEntranceMusic()
* `void` PlayIntercomSound(bool start)
* `void` RemoveDoors()
* `void` RemoveTeslaGates()
* `void` SetElevatorsMovingSpeed(float newSpeed)
* `void` SetFemurBreakerState(bool enabled)
* `void` SetIntercomSpeaker(Player player)
* `void` ShakeScreen(float times)
* `void` ShowHint(string message, float duration)
* `global::UnityEngine.GameObject` SpawnBot(RoleType role, string name, float health, global::UnityEngine.Vector3 position, global::UnityEngine.Vector3 rotation, global::UnityEngine.Vector3 scale)
* `void` SpawnGrenade(bool frag, global::UnityEngine.Vector3 position)
* `void` SpawnGrenade(string grenadeType, global::UnityEngine.Vector3 position)
* `global::UnityEngine.GameObject` SpawnPlayer(RoleType role, string name, string userSteamID, global::UnityEngine.Vector3 position, global::UnityEngine.Vector3 rotation, global::UnityEngine.Vector3 scale)
* `void` UnitUpdate()

# Properties
* `int` roundtime;
* `List<Tesla>` Teslas { get; }
* `List<Room>` Rooms { get; }
* `List<Ragdoll>` Ragdolls { get; }
* `List<Generator>` Generators { get; }
* `List<Lift>` Lifts { get; }
* `List<Door>` Doors { get; }
* `CassieList` Cassies { get; }
* `MapListBroadcasts` Broadcasts { get; }
* `List<WorkStation>` WorkStations { get; }
* `List<Pickup>` Pickups { get; }