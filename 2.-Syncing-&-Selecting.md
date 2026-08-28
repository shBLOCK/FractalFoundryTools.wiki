You can use assemblers followed by disassemblers to implement a basic "sync" or "barrier" logic.<br>
This will wait until both shapes are present before allowing them to pass at the same time.<br>
You can obviously also chain multiple assemblers & disassemblers together to sync more shapes.<br>
<img width="1367" height="420" alt="image" src="https://github.com/user-attachments/assets/8a422452-a156-4dcb-9936-dc598b3d649e" />

Combined with mergers this can be used to implement "select" logic:
<img width="1346" height="462" alt="image" src="https://github.com/user-attachments/assets/d247a28b-0f65-4f81-a6b8-88d313a4fcdb" />
This will output either the "True" shape or the "False" shape depending on the input shape and the filter condition set in the splitter.